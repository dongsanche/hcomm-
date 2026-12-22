# A5 的网络出口：NPU 能否发出 RoCE

本文回答一个问题：**Ascend 950PR / 950DT（下称 A5）的 NPU 能不能从自己的网口发出 RoCE 报文**，并说明 A+K 服务器上 A5 跨服务器通信的几种方式。所有结论都对应到仓库内的代码或文档。

## 结论

1. **A5 的 NPU 自己的网口不出 RoCE，只出 UB。** 在 A5 上创建设备侧的 RoCE Endpoint 会被代码拒绝。
2. **A5 上的 RoCE 只能由主机侧网卡发出。** NPU 可以驱动主机网卡，但报文由网卡生成。
3. **A+K 服务器上，A5 跨服务器有两类办法**：
   - UBoE：UB 承载在以太网上，从 NPU 自己的网口发出，要求机型带这个出口（`0x23`、`0x25`、`0x29` 三种机型没有）。
   - RoCE：借用主机的以太网网卡。

## 依据

### 依据一：代码里的“A+K”指哪些机型

“A+K”在代码里出现在两处，需要合起来看：一处定义了“A+K Server”这个形态的编码，另一处列出了它的具体机型 ID。

**第一处：整机形态的编码。** `src/base_comm/resources/ccu/ccu_device/ccu_res_specs.cc:268` 的注释规定，主板 ID 的第 5 到 7 位表示整机形态：

```c
 * bit[7:5] 区分整机形态(当前POD和EVB没有区分A+X或A+K)
 * {
 *  000: 天成 POD
 *  001: A+K Server
 *  010: A+X Server
 *  011: PCIE标卡
```

同一文件第 322 行按这个规则取出这 3 位，第 289、298 行把取值 `0x1` 对应到枚举 `MAINBOARD_A_K_SERVER`：

```cpp
uint64_t mainboardId = (static_cast<uint64_t>(val) >> BITS_5) & MASK_7; // 提取val的5-7位，判断整机形态
```

```cpp
constexpr uint64_t A_K_SERVER_MAINBOARD = 0x1;
       {A_K_SERVER_MAINBOARD, Hccl::HcclMainboardId::MAINBOARD_A_K_SERVER},
```

主板 ID 的值来自运行时接口 `aclrtGetDeviceInfo`（第 308、312 行）。

**第二处：A5 上属于 A+K Server 的具体机型 ID。** `src/base_comm/resources/hccp/rdma_service/rs_nda.c:160` 有一张针对 950 的白名单，按机型注释了形态：

```c
static const uint8_t gUbMainboardIdList950[] = {
    0x03, 0x05, 0x07,                                           /* 天成 POD */
    0x21, 0x23, 0x25, 0x27, 0x29, 0x2B, 0x2D, 0x2F, 0x31, 0x33, /* A+K Server */
    0x44, 0x46, 0x48, 0x4A, 0x4C,                               /* A+X Server */
};
```

这张表说明，在 A5 上 `0x23`、`0x25`、`0x27`、`0x29`、`0x2B` 等机型属于 A+K Server。它们的高 3 位都是 `001`，与第一处的编码一致。

**这些机型在拓扑代码里的名称。** `src/legacy/ascend950/framework/topo/topo_addr_info/src/hal.h:85`：

```c
#define MAIN_BOARD_ID_SERVER_TYPE1 (0x23)
#define MAIN_BOARD_ID_SERVER_8PMESH (0x25)
#define MAIN_BOARD_ID_SERVER_8PMESH_UBOE (0x27)
#define MAIN_BOARD_ID_SERVER_8PMESH_NOSP (0x29)
#define MAIN_BOARD_ID_SERVER_8PMESH_NOSP_UBOE (0x2B)
```

下文的“依据二”和“依据三”以这五种机型为例，查看它们的 NPU 网络层。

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

### 依据三：服务器规则表的 RoCE 层用的是主机网卡地址，不是 NPU 网口

服务器上每种机型的规则末尾都有一项 `CLOS_LEVEL3`，定义在 `product_server.c:35`：

```c
#define CLOS_LEVEL3 \
    {.level = NET_LAYER_ROCE, .netType = NET_TYPE_CLOS, .ueNum = 0, .instanceIdFunc = GetNetInstanceIdForCluster}
```

`ueNum = 0` 的意思是：这一层不列出任何 NPU 的网口（代码里称 UB Entity）。其他各层都在 `ueList` 里写明使用 NPU 的哪个网口，例如 `{.dieId = UDIE_0, .feId = 0, .type = UE_TYPE_UBOE}`。RoCE 层没有这样一项。

RoCE 层的地址另取。`product_server.c:658` 对它单独分流：

```c
    /* RoCE 层（level 3）走独立路径，不查 UEList */
    if (levelInfo->level == NET_LAYER_ROCE) {
        return ProcessLayerRoce(npuId, layer);
    }
```

`ProcessLayerRoce` 在 `rank_info_types.c:339`，它调用 `GetRoceIpFromXml` 取地址，并把端口标记为 `d2h`：

```c
    TopoAddrResult ret = GetRoceIpFromXml(npu_id, &ip);
    if (ret != TOPO_SUCCESS || ip.addr[0] == '\0') {
        return (ret != TOPO_SUCCESS) ? ret : TOPO_ERR_NOT_FOUND;
    }
    NetLayerInit(layer, PROC_ROCE_LEVEL, "cluster");
    ...
    AddrAddPort(&addr, "d2h");
```

`GetRoceIpFromXml` 在 `npu_nic_affinity.c:1648`，头文件 `npu_nic_affinity.h:26` 对它的说明是：

> 优先解析 virtualTopology.xml 得到 NPU-NIC 亲和关系；XML 不可用时改用驱动接口 hal_get_topo_info_by_device_id_and_nic_name 构建亲和矩阵。随后在亲和且地址可解析的网卡中按分组规则为该 NPU 分配 IP；网卡地址优先读取 HCA 的 GID 表

也就是说，这一层的 RoCE 地址是与该 NPU 亲和的那块主机网卡的 IP。如果取不到地址，这一层不会加入拓扑。

这条依据说明：A+K 服务器上 A5 的 RoCE 确实存在，但它的出口是与 NPU 配对的主机网卡，不是 NPU 自己的网口。

### 依据四：设备侧 RoCE Endpoint 只允许 A2 创建

用户通过接口 `HcommEndpointCreate` 创建 Endpoint，传入协议和位置（主机侧或设备侧）。`src/base_comm/resources/endpoints/endpoint.cc:136` 按“协议 + 位置”选择 Endpoint 类，RoCE 的两项是：

| 协议 | 位置 | 创建的类 |
|---|---|---|
| `COMM_PROTOCOL_ROCE` | `ENDPOINT_LOC_TYPE_HOST` | `CpuRoceEndpoint` |
| `COMM_PROTOCOL_ROCE` | `ENDPOINT_LOC_TYPE_DEVICE` | `AicpuTsRoceEndpoint` |

“设备侧 RoCE”指的就是后一项：RoCE 使用部署在设备侧的网卡。`AicpuTsRoceEndpoint` 取网卡时把部署位置写死为设备侧（`aicpu_ts_roce_endpoint.cc:147`）：

```cpp
    info.netdevDeployment = HCCL_NETDEV_DEPLOYMENT_DEVICE;
```

这个类虽然以 AICPU_TS 命名，AICPU_TS 和 AIV 两种引擎的设备侧 RoCE 通道用的都是它（`aicpu_ts_roce_dev_loc_channel.cc:243`、`aiv_roce_dev_loc_channel.cc:312`）。

`HcommEndpointCreate` 创建对象后会调用它的 `Init`（`hcomm_endpoint_c_adpt.cc:242`）。`aicpu_ts_roce_endpoint.cc:181` 的 `Init` 有两道检查：

```cpp
HcclResult AicpuTsRoceEndpoint::Init()
{
    if (endpointDesc_.loc.locType != ENDPOINT_LOC_TYPE_DEVICE) {
        return HCCL_E_NOT_SUPPORT;
    }
    CHK_RET(CheckDevTypeSupport(
        {DevType::DEV_TYPE_910B, DevType::DEV_TYPE_910_93}, endpointDesc_.protocol, endpointDesc_.loc.locType));
```

`CheckDevTypeSupport` 在 `src/base_comm/common/dev_type_utils.cc`，当前芯片类型不在列表里就返回 `HCCL_E_NOT_SUPPORT`。列表里只有 `DEV_TYPE_910B` 和 `DEV_TYPE_910_93`，没有 950。所以在 A5 上创建设备侧 RoCE Endpoint 时，`HcommEndpointCreate` 会返回失败。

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

HCOMM 在代码里按机型判断走哪种直连方式。`rs_nda.c` 的 `RsNdaGetDirectFlagByDevAttr`（第 200 行）读取主板 ID：ID 在上面那张白名单里，直连方式记为 `DIRECT_FLAG_UB`；不在里面，默认记为 `DIRECT_FLAG_PCIE`。A+K Server 的机型 ID 都在白名单里，所以按这段代码，A5 的 A+K 服务器走的是前一种。

RoCE 主机网卡通道据此选择队列的 DMA 方式（`roce_host_loc_connection.cc:153` 的 `GetDmaMode`）：`DIRECT_FLAG_UB` 对应 `QBUF_DMA_MODE_INDEP_UB`，`DIRECT_FLAG_PCIE` 对应 `QBUF_DMA_MODE_DEFAULT`。通道通过 `RaNdaGetDirectFlag` 取得直连方式（`rdma_agent/client/ra_nda.c:17`）。从 `RaNdaGetDirectFlag` 到 `rdevCb->directFlag` 之间经过代理进程的通信，这段调用链我没有逐行核对。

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

- 网卡驱动库接口 `RaSendWr` 和运行时接口 `hrtRDMASend` 的实现不在本仓库。
- 机型 `0x23` 的规则表条目存在，但没有进一步核对其硬件配置。
- `hal.h` 把 `0x2D`、`0x2F` 命名为 `POD_FLEX`，而 `rs_nda.c` 的白名单把这两个 ID 归为 A+K Server。两处命名不一致，原因未知。
