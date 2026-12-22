# NPU 如何发送 UB：AICPU_TS 与 AIV 两条通路

本文回答两个问题：**Ascend 950PR / 950DT（下称 A5）的 NPU 怎样通过 UB 互联发送数据**，以及 **AICPU 和 AIV 在这个过程中各自做什么**。所有结论都对应到仓库内的代码。

## 结论

1. NPU 发送 UB 有两条通路，区别在于由谁下达“搬数据”的命令。
2. **AICPU_TS 通路**：AICPU 把一条工作元素写进发送队列，再让任务调度器敲门铃，由 UB 引擎搬运数据。
3. **AIV 通路**：Vector 核上的通信算子直接向对端地址做内存拷贝。没有工作元素，没有队列，也没有门铃。
4. AICPU_TS 直驱主机网卡发送 RoCE 时，用的也是“写工作元素、敲门铃”这一套做法。

## 名词说明

| 名词 | 含义 |
|---|---|
| UB 互联 | NPU 之间的互联网络（UnifiedBus）。本文说“发 UB”指的是通过它通信 |
| 核内缓存 | 每个 AI 核上的本地缓存，AscendC 里也叫 UB（Unified Buffer）。它与 UB 互联是两回事 |
| AICPU | NPU 芯片上专门运行控制程序的处理器，不做计算 |
| AIV | AI Vector，NPU 上的向量核。AIV 引擎让向量核直接运行通信算子 |
| TS | 任务调度器（Task Schedule），按顺序执行下发给 NPU 的任务 |
| jetty | UB 互联上的发送队列，作用类似 RoCE 里的 QP |
| 工作元素 | 放在发送队列里的一条命令，描述一次数据搬运。代码里叫 WQE 或 SQE |

代码里同时出现“UB 互联”和“核内缓存”两种 UB。例如下文的 `UB_MAX_DATA_SIZE` 指核内缓存的大小，`UDMA_OPC_WRITE` 里的 UDMA 指 UB 互联的搬运引擎。

## 通路一：AICPU_TS

代码在 `src/legacy/ascend950/` 下，分三处：指令执行器、连接、任务流。

### 第 1 步：指令执行器逐条执行通信指令

`framework/service/aicpu/ins_executor.h:23` 定义了 `InsExecutor`，它接收一个指令队列并逐条执行：

```cpp
class InsExecutor {
public:
    explicit InsExecutor(ResMgrFetcher* resMgrFetcher);
    void Execute(const InsQueue& insQueue);
```

执行到数据搬运类指令时，它调用 UB 传输层发出数据（`unified_platform/resource/transport/aicpu/ub_transport_lite_impl.cc:687`）：

```cpp
    CHK_RET(conn->Write(locRmaBufSlicelite, rmtRmaBufSlicelite, cfg, stream, connOut));
```

### 第 2 步：AICPU 填工作元素

`UbConnLite::Write` 在 `unified_platform/resource/connection/aicpu/ub_conn_lite.cc:438`。数据先按上限切片（`ProcessSlices`，第 135 行），每一片填一个工作元素（`FillOneSqeWrite`，第 253 行）：

```cpp
    sqe->comm.inlineEn = 0;
    CHK_RET(FillCommSqe(&(sqe->comm), rmt, cfg, opCode, slicePos));
    FillLocalSgeSqe(&(sqe->u.sge), loc);
```

工作元素的内容是对端地址、本片数据的地址和长度、操作码。操作码的定义在 `udma_data_struct.h:26`，包括写、读、带通知的写等：

```cpp
    UDMA_OPC_SEND, UDMA_OPC_SEND_WITH_IMM, UDMA_OPC_SEND_WITH_INVALID, UDMA_OPC_WRITE,
    UDMA_OPC_WRITE_WITH_IMM, UDMA_OPC_READ = 0x6, UDMA_OPC_CAS, UDMA_OPC_FAA = 0xb, UDMA_OPC_NOP = 0x11,
```

工作元素有两种大小（`udma_data_struct.h:156` 和 `:164`）：

| 结构 | 大小 | 用途 |
|---|---|---|
| `UdmaSqeWrite` | 64 字节 | 普通的写或读 |
| `UdmaSqeWriteWithNotify` | 96 字节 | 写数据的同时通知对端 |

每一片的最大长度是 256MB（`ub_conn_lite.cc:41`）：

```cpp
constexpr u32 UB_DMA_MAX_READ_WEITE_SIZE = 256 * 1024 * 1024; // Byte, UB协议一次传输的最大size
```

### 第 3 步：AICPU 把工作元素写进 jetty 的发送队列

`LaunchOneWqe` 在 `ub_conn_lite.cc:279`：

```cpp
    // pi维护用于传入DB Send用于Rtsq 敲door bell，要求u16数据结构并且自然增长
    SetPi(GetPi() + 1);

    // 写wqe到va
    u8* va = ReinterpretAs<u8*>(sqVa_ + sqOffset * SQE_SIZE_64);
    if (!dwqeCacheLocked_) {
        auto ret = memcpy_sp(va, SQE_SIZE_64, sqe, SQE_SIZE_64);
```

`pi` 是发送队列的生产者下标，每写入一条工作元素就加 1。后面敲门铃时要把它告诉 UB 引擎。

### 第 4 步：AICPU 生成一条门铃任务

`RtsqA5::UbDbSend` 在 `unified_platform/resource/stream/aicpu/rtsq_a5.cc:673`：

```cpp
void RtsqA5::UbDbSend(const UbJettyLiteId& jettyLiteId, u16 piValue, u16 seqIdx, UbTransportLiteImpl* transport)
{
    ...
    BuildA5SqeUbDbSend(streamId_, CurrentTaskId(), jettyLiteId, piValue, GetCurrSqeBuffer());
```

`BuildA5SqeUbDbSend` 在 `sqe_build_a5.h:190`，它生成一条类型为 `RT_91095_SQE_TYPE_UBDMA` 的任务（`sqe_v82.h:31`），内容是 jetty 的编号和第 3 步的生产者下标。

### 第 5 步：任务批量提交给任务调度器

`RtsqA5::LaunchTask` 在 `rtsq_a5.cc:309`，把攒下的任务从本地缓冲复制进任务队列，并更新队尾：

```cpp
    CHK_RET_THROW(InternalException, "[RtsqA5::LaunchTask] CopySqeBufToSq failed", CopySqeBufToSq(locBuf));
    ...
    u32 newTail = (GetSharedTail() + pendingSqeCnt_) % sqDepth_;
```

本地缓冲一次最多放 128 条任务（`rtsq_base.h:35`）：

```cpp
constexpr u32 PER_LAUNCH_SQE_CNT = 128;
```

指令执行器在处理每条流的指令时触发这一步，例如从流上的调用是 `ins_executor.cc:224`：

```cpp
                slaveStream->GetRtsq()->LaunchTask();
```

### 第 6 步：任务调度器敲门铃，UB 引擎搬运数据

任务调度器执行第 4 步生成的门铃任务，通知 UB 引擎“这个 jetty 的发送队列里有新工作元素，一直排到第几个”。UB 引擎随后从队列里取出工作元素，按里面的地址和长度搬运数据。

### 小结

```
指令执行器 InsExecutor
  → UbConnLite 填工作元素（64 或 96 字节），写入 jetty 发送队列
  → RtsqA5::UbDbSend 生成门铃任务
  → RtsqA5::LaunchTask 把任务提交给任务调度器（一次最多 128 条）
  → 任务调度器敲门铃
  → UB 引擎读取工作元素，搬运数据
```

AICPU 负责前四步，也就是“写工作元素”和“安排门铃”。真正敲门铃的是任务调度器，搬数据的是 UB 引擎。

## 通路二：AIV

代码在 `src/legacy/ascend950/service/collective/alg/coll_alg_factory/alg_aiv_instruction/`。这些文件是运行在 Vector 核上的算子代码，基类是 `aiv_communication_base_v2.h` 里的 `AivCommBase`。

### 第 1 步：算子启动时读入一张地址表

`InitBuffArray` 在 `aiv_communication_base_v2.h:267`：

```cpp
    __aicore__ inline void InitBuffArray(GM_ADDR buffIn)
    {
        GlobalTensor<uint64_t> ipcBufferGlobal;
        ipcBufferGlobal.SetGlobalBuffer((__gm__ uint64_t*)(buffIn));
        for (int i = 0; i < rankSize_; i++) {
            GM_IN[i] = (GM_ADDR)ipcBufferGlobal.GetValue(i);
            GM_OUT[i]
                = (GM_ADDR)ipcBufferGlobal.GetValue(BUFFER_OUT_ADDR_OFFSET / sizeof(uint64_t) + i) + FLAG_ADDR_OFFSET;
        }
```

对通信域里的每个 rank，表里记了两个地址：它的数据缓冲区（`GM_IN`）和它的通知区（`GM_OUT`），都是在本卡看来可以直接访问的地址。有了这张表，算子用普通的内存读写指令就能访问任何一张卡。

### 第 2 步：算子直接拷贝数据

`CpGM2GM` 在 `aiv_communication_base_v2.h:539`：

```cpp
    uint64_t maxCountPerLoop = UB_MAX_DATA_SIZE / sizeof(T);
    ...
    while (count > 0) {
        uint64_t curCount = count > maxCountPerLoop ? maxCountPerLoop : count;
        LocalTensor<T> localIn = inOutQue.AllocTensor<T>();
        DataCopyGM2UB(localIn, inputGT[curOffset], curCount);
        inOutQue.EnQue(localIn);
        LocalTensor<T> localOut = inOutQue.DeQue<T>();
        DataCopyUB2GM(outputGT[curOffset], localOut, curCount);
```

拷贝分两步：先从源地址读进核内缓存，再从核内缓存写到目标地址。目标地址落在哪张卡上，由第 1 步的地址表决定。一次最多搬 190KB（`UB_MAX_DATA_SIZE`，第 142 行），数据量大时分多次。

### 第 3 步：算子写通知标志

`Record` 在第 378 行：

```cpp
    d2hGlobal.SetGlobalBuffer(reinterpret_cast<__gm__ int32_t*>(GM_OUT[targetRank] + flag_offset * UB_ALIGN_SIZE));
    localTagTensor.SetValue(0, curTag);
    pipe_barrier(PIPE_ALL);
    DataCopyUB2GM(d2hGlobal, localTagTensor, UB_ALIGN_SIZE / sizeof(int32_t));
```

它把一个标志值写到目标 rank 的通知区。

### 第 4 步：算子等通知标志

`WaitFlag` 在第 387 行：

```cpp
    while (true) {
        int64_t st = AscendC::GetSystemCycle();
        while (AscendC::GetSystemCycle() - st < AIV_SPIN_WAIT_CYCLES) {
        }
        DataCopyGM2UB(localTagTensor, d2hGlobal, UB_ALIGN_SIZE / sizeof(int32_t));
        pipe_barrier(PIPE_ALL);
        if (localTagTensor.GetValue(0) == curTag) {
            break;
        }
    }
```

它反复读目标 rank 的通知区，直到读到期望的值。两次读取之间间隔 3000 个系统周期（`AIV_SPIN_WAIT_CYCLES`，第 31 行）。

### 例子：全收集

`aiv_all_gather_mesh_1d.h:154` 起，每个 rank 的做法是：

1. 把自己的数据拷进自己的数据缓冲区：`GM_IN[rank_]`（第 154 到 156 行）。
2. 向其他每个 rank 的通知区写一个“数据已就绪”的标志（第 165 行，`Record(rank, rank_, tag)`）。
3. 等到某个 rank 发来的就绪标志后，从它的数据缓冲区把数据拷到自己的输出区（第 170、171 行）。
4. 向这个 rank 的通知区写一个“已读完”的标志，并等它发来的同类标志（第 173、176 行）。

也就是说，数据由每张卡自己放进缓冲区并通知同伴，各卡再直接去读其他卡的缓冲区。

### 小结

```
Vector 核上的通信算子
  → 启动时读入各 rank 的地址表
  → 直接向对端地址做内存拷贝（经核内缓存中转，一次最多 190KB）
  → 向对端通知区写标志，或反复读对端通知区
```

整个过程没有 AICPU、工作元素、队列和门铃。

## 两条通路的对比

| | AICPU_TS | AIV |
|---|---|---|
| 谁下达搬数据的命令 | AICPU | Vector 核上的通信算子 |
| 命令的形式 | 工作元素（64 或 96 字节） | 内存拷贝指令 |
| 是否经过任务调度器 | 是，门铃由它来敲 | 否 |
| 是否使用队列和门铃 | 是（jetty） | 否 |
| 通知方式 | 工作元素里带通知字段 | 算子直接读写标志 |
| 占用的资源 | AICPU 和 UB 引擎 | Vector 核和核内缓存 |
| 单次数据量上限 | 一个工作元素 256MB | 一次拷贝 190KB，分多次 |

AIV 占用 Vector 核，这些核在通信期间不能做计算。AICPU_TS 不占用 Vector 核，但每次发送都要经过 AICPU 和任务调度器。

## 与 RoCE 通路的关系

A5 的 RoCE 只能从主机网卡发出，见 [A5 的网络出口](./a5-npu-network-egress.md)。AICPU_TS 直驱主机网卡时，做法与本文的通路一相同：AICPU 写工作元素，任务调度器敲门铃。区别有两点：

- 工作元素的格式按主机网卡的要求组装，而不是 UB 引擎的格式。
- 敲的是主机网卡的 doorbell，由网卡从 NPU 内存取数据并发报文，而不是 UB 引擎。

门铃任务也不同：RoCE 用的是 `RtsqA5::RdmaDbSend`（`rtsq_a5.cc:698`），生成一条“向门铃地址写一个 64 位值”的任务。

## 尚未确认的事项

- Vector 核向对端地址写入后，硬件怎样把数据送到另一张卡，这部分不在本仓库。
- 第 1 步里 AIV 算子读入的地址表由谁、在什么时候准备好，本文没有追踪。
- A5 上每种集合通信实际选用哪个 AIV 算子，这层选择逻辑没有逐条核对。本文读的是文件名带 `mesh` 的几个算子。
- AICPU_TS 通路的任务完成回收（`RtsqA5::PollCompletion`，`rtsq_a5.cc:795`）本文没有展开。
