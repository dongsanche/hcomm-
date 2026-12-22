# A5 的网络出口：NPU 能否发出 RoCE

本文回答一个问题：**Ascend 950PR / 950DT（下称 A5）的 NPU 能不能从自己的网口发出 RoCE 报文**，并说明 A+K 服务器上 A5 跨服务器通信的几种方式。所有结论都对应到仓库内的代码或文档。

## 结论

1. **A5 的 NPU 自己的网口不出 RoCE，只出 UB。** 在 A5 上创建设备侧的 RoCE Endpoint 会被代码拒绝。
2. **A5 上的 RoCE 只能由主机侧网卡发出。** NPU 可以驱动主机网卡，但报文由网卡生成。
3. **A+K 服务器上，A5 跨服务器有两类办法**：
   - UBoE：UB 承载在以太网上，从 NPU 自己的网口发出，要求机型带这个出口（`0x23`、`0x25`、`0x29` 三种机型没有）。
   - RoCE：借用主机的以太网网卡。

## 依据

### 依据一：A+K 服务器的机型

HCOMM 用主控板 ID 区分整机形态，ID 的高 3 位是形态（`src/base_comm/resources/ccu/ccu_device/ccu_res_specs.cc`）。其中 `001` 是 A+K Server，`010` 是 A+X Server，`000` 是天成 POD。

A5 的 A+K 服务器机型定义在 `src/legacy/ascend950/framework/topo/topo_addr_info/src/hal.h`：

```c
#define MAIN_BOARD_ID_SERVER_TYPE1 (0x23)
#define MAIN_BOARD_ID_SERVER_8PMESH (0x25)
#define MAIN_BOARD_ID_SERVER_8PMESH_UBOE (0x27)
#define MAIN_BOARD_ID_SERVER_8PMESH_NOSP (0x29)
#define MAIN_BOARD_ID_SERVER_8PMESH_NOSP_UBOE (0x2B)
```

### 依据二：各机型的 NPU 网络层

规则表在 `src/legacy/ascend950/framework/topo/topo_addr_info/src/product_server.c`。以 `0x27` 为例，省略了与网口类型无关的字段：

```c
{
    .mainBoardId = {MAIN_BOARD_ID_SERVER_8PMESH_UBOE, MAIN_BOARD_INVALID},
    .levelNum = 4,
    {
        { .level = 0, ... {.dieId = UDIE_1, .feId = MAX_UE_ID, .type = UE_TYPE_MESH} },
        { .level = 1, ... {.dieId = UDIE_0, .feId = 3, .type = UE_TYPE_CLOS} },
        { .level = 2, ... {.dieId = UDIE_0, .feId = 0, .type = UE_TYPE_UBOE, .ports = "1/8"} },
        CLOS_LEVEL3
    }
},
```

五种机型的差别在于有没有第 1 层和第 2 层：

| 机型 ID | 名称 | 第 0 层（服务器内） | 第 1 层（超节点平面） | 第 2 层（跨集群） |
|---|---|---|---|---|
| `0x23` | SERVER_TYPE1 | mesh | 有 | 无 |
| `0x25` | SERVER_8PMESH | mesh | 有 | 无 |
| `0x27` | SERVER_8PMESH_UBOE | mesh | 有 | UBoE |
| `0x29` | SERVER_8PMESH_NOSP | mesh | 无 | 无 |
| `0x2B` | SERVER_8PMESH_NOSP_UBOE | mesh | 无 | UBoE |

表中 NPU 的网口类型只有 `UE_TYPE_MESH`、`UE_TYPE_CLOS`、`UE_TYPE_UBOE` 三种，都是 UB 类。

### 依据三：规则表里的 RoCE 层没有 NPU 网口

每条规则末尾的 `CLOS_LEVEL3` 定义在 `product_server.c:36`：

```c
{.level = NET_LAYER_ROCE, .netType = NET_TYPE_CLOS, .ueNum = 0, .instanceIdFunc = GetNetInstanceIdForCluster}
```

这一层的编号是 `NET_LAYER_ROCE`，但 `ueNum = 0`，即没有任何 NPU 网口，只是一个占位。

### 依据四：设备侧 RoCE Endpoint 只允许 A2 创建

`src/base_comm/resources/endpoints/aicpu_ts_roce_endpoint.cc` 的 `Init`：

```cpp
HcclResult AicpuTsRoceEndpoint::Init()
{
    if (endpointDesc_.loc.locType != ENDPOINT_LOC_TYPE_DEVICE) {
        return HCCL_E_NOT_SUPPORT;
    }
    CHK_RET(CheckDevTypeSupport(
        {DevType::DEV_TYPE_910B, DevType::DEV_TYPE_910_93}, endpointDesc_.protocol, endpointDesc_.loc.locType));
```

`CheckDevTypeSupport` 在 `src/base_comm/common/dev_type_utils.cc`，当前芯片类型不在列表里就返回 `HCCL_E_NOT_SUPPORT`。列表里只有 `DEV_TYPE_910B` 和 `DEV_TYPE_910_93`，没有 950。

### 依据五：文档对网卡位置与协议的规定

`docs/zh/api_ref/comm_opdev/control_plane_api/basic_resource_mgmt/HcommEndpointCreate.md` 对 Ascend 950PR / 950DT 的规定：

| Endpoint 位置 | 支持的协议 |
|---|---|
| 主机侧 | RoCE、UB_CTP |
| 设备侧 | UB_CTP、UB_MEM、PCIe、UBoE、UB_RTP |

设备侧没有 RoCE，与依据四一致。

## NPU 借主机网卡发 RoCE 的方式

RoCE 的模型是网络语义：建链时交换 QP 信息和内存访问钥匙，数据面由硬件做单边读写。HCOMM 的通道类型定义在 `src/base_comm/resources/endpoint_pairs/channels/channel.h` 的 `HcommChannelKind`。A5 上可用的 RoCE 通道有三条，区别在于谁来写工作元素、谁来敲门铃。

| 通道类型 | 引擎 | 写工作元素 | 敲门铃 |
|---|---|---|---|
| `AICPU_TS_ROCE_HOST_LOC` | AICPU_TS | AICPU | AICPU 生成任务，由 TS 执行 |
| `AIV_ROCE` | AIV | Vector Core 上的通信算子 | 通信算子 |
| `CPU_ROCE` | CPU | CPU 调用网卡接口 | 网卡接口内部完成 |

三条通道的报文都由主机网卡生成。NPU 或 CPU 只负责往队列里写工作元素，数据由网卡自己来取。

### AICPU_TS 直驱主机网卡

实现位于 `src/base_comm/resources/endpoint_pairs/channels/aicpu/roce_host_loc/`，目录内有 `README.md` 说明模块结构。

建链（`roce_host_loc_connection.cc`）：

1. 创建 CQ 和 QP。创建 QP 时传入的内存分配回调是 `aclrtMalloc`，队列缓冲分配在 NPU 内存里。
2. 设置 QoS、超时、重试次数。
3. 通过 Socket 交换 `qpn`、`psn`、`gid` 等参数（`channels/host/exchange_rdma_conn_dto.h`）。
4. 把本端 QP 和对端参数绑定，状态迁移到可收发。
5. 把队列地址、深度、门铃基地址序列化后下发给 AICPU。

发包（`device/roce_host_loc_conn_lite.cc`）：

1. 按 2GB（`RDMA_DMA_MAX_SIZE`）切片。
2. 每片组装一个 64 字节的工作元素，写入 NPU 内存中的发送队列。工作元素的格式在 `device/roce_vendor_1825_ops.h`。
3. 生成门铃地址和门铃值，交给 TS 写到网卡门铃地址。TS 执行的是一条 `WRITE_VALUE` 类型的 SQE（`sqe_build_a5.cc` 的 `BuildA5SqeRdmaDbSend`）。
4. 网卡收到门铃后，通过总线从 NPU 内存读取工作元素和数据，发出报文。

### 使用主机网卡的前提

`docs/zh/api_ref/comm_opdev/control_plane_api/basic_resource_mgmt/HcommChannelCreate.md` 对 AICPU_TS 和 AIV 引擎使用主机 RoCE 网卡列了两个条件：

- 网卡驱动支持 NDA（NPU 直接操作网卡，不需要主机 CPU 代理），例如基于 Hi1825 芯片的 SP561 系列网卡。
- 总线体系支持：AIV 引擎支持 PCIe 总线体系下的 NDA，AICPU_TS 引擎不支持。

### CPU 引擎

实现位于 `channels/host/host_cpu_roce_channel.cc`。这是标准的 RDMA 编程方式，由 CPU 直接调用网卡的 verbs 接口：

```
注册内存，得到 lkey
  → 填工作请求：本地地址、lkey、对端地址、rkey、操作码
  → ibv_post_send
  → 需要确认完成时 ibv_poll_cq
```

`ibv_post_send` 返回 `ENOMEM` 表示发送队列满，HCOMM 返回 `HCCL_E_AGAIN`，由上层重试。只有每个操作的最后一篇生成完成项。

## 尚未确认的事项

- A+K 服务器里 NPU 与主机之间走哪种总线，以及 AICPU_TS 直驱主机网卡在具体机型上是否可用，仓库内没有说明。
- AIV 通信算子内部写工作元素和敲门铃的代码不在本仓库，仓库里只有通道和资源布局。
- 网卡驱动库接口 `RaSendWr` 和运行时接口 `hrtRDMASend` 的实现不在本仓库。
- 机型 `0x23` 的规则表条目存在，但没有进一步核对其硬件配置。
