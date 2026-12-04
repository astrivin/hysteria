# 移动网络固定源端口重连诊断

## 结论与推荐配置

2026-12-04 对 `f0ec5cd07625bbef2dc32c31814356b5377def90` 的生产实现进行审查和隔离测试后，确认了一种固定四元组重连失败：中间 NAT 保留旧 `SYN_SENT` 记录，新连接初始序号按 TCP 序号比较明显落后于旧值时，同一客户端源端口的新握手可能无法完成。更换源端口，在保留旧记录的情况下即可恢复。

这是已实测的 TCP 状态跟踪兼容限制。它与“蜂窝待机后失败、重启客户端仍失败、更换网络或飞行模式恢复”的报告吻合，但本次没有取得故障手机和运营商网络的抓包，不能认定它已经完整解释该设备上的每一次长时间断网。

客户端推荐使用现有的自动源端口功能：省略 `localAddr`，或显式写成 `":0"`。例如保留本次用户的其他参数：

```yaml
transport:
  type: faketcp
  faketcp:
    localAddr: ":0"
    autoFirewall: true
    mtu: 1460
    handshakeTimeout: 5s
    host: www.189.cn
```

服务端监听端口、认证和 TLS 配置无需调整。自动防火墙客户端规则只匹配服务器目标 IP 与端口，已覆盖不同客户端源端口；重连不会重新修改规则。客户端重新分配源端口与服务端端口跳跃不同，后者仍不受 FakeTCP 支持。

端口 `0` 表示每次新连接由内核重新申请临时端口，不保证绝不重复，也不能控制运营商最终选择的公网 NAT 映射。固定端口仍保留原有语义，不会在失败时被程序静默替换。

## 源码审查

本次生产代码没有改动。审查确认：

- [`resolveDialAddr`](extras/transport/faketcp/addr.go) 每次查询当前路由选取源 IP；配置非零端口时保留该端口，否则传递端口 `0`。
- [`openSocket`](extras/transport/faketcp/socket_linux.go) 通过仅绑定、未连接的 TCP socket 预留端口，再创建 Raw Socket。端口 `0` 由内核分配；关闭连接会释放两个 socket，但不等于向路径中的设备发送了正常 TCP 关闭握手。
- [`newConn` 和 `handshake`](extras/transport/faketcp/conn.go) 每次连接生成新的随机初始序号，同一次握手重试保留该序号。客户端可以收到正确的 SYN-ACK，但后续 ACK/hello 仍可能被中间设备拒绝。
- 服务端 peer 按双方 IP/端口区分；新的 SYN 仍能获得 SYN-ACK。旧 peer 过期、重建和同端口替换不等于中间设备 conntrack 也已刷新。
- [`startFakeTCPFirewall`](app/cmd/faketcp.go) 和 [`SetupFakeTCP`](app/internal/firewall/faketcp_linux.go) 不将客户端源端口写入自动规则，无需为自动端口增加运行时规则更新。

新增 `TestMobileIdleSameTupleReconnect` 覆盖旧 peer 在 SYN 前过期、在首次 SYN-ACK 后过期，以及新 ISN、相同 ISN 配新 nonce 的四种组合。生产握手、peer 清理和双向数据路径在模拟网络中运行，`-race -count=20` 通过。这一结果用于排查进程内状态机，不代表已经验证真实运营商链路。

## 真实内核与 NAT 复现

诊断代码独立提交于 [`a5eecd012c895233ee1fc154787de88538e5f92a`](https://github.com/astrivin/hysteria/commit/a5eecd012c895233ee1fc154787de88538e5f92a)，生产文件与上述基线一致。

首轮 [GitHub Actions 47306639231](https://github.com/astrivin/hysteria/actions/runs/47306639231) 在 Ubuntu 26.04、Linux `7.0.0-1020-azure` 上执行。程序使用真实 Raw Socket 和生产握手、报文编码、Host 前导及回显路径；只在测试中指定初始序号，使窗口前进/倒退可重复。

- 客户端：`10.210.0.2:7001`。
- 服务端：`10.211.0.2:6666`。
- SNAT：`10.211.0.1:7401`。
- 新端口恢复对照：客户端 `7002`，SNAT `7402`。
- 客户端 Host 为 `www.189.cn`，MTU 为 `1460`，握手超时为 `5s`。
- 路由器保留默认 `nf_conntrack_tcp_loose=1`、`nf_conntrack_tcp_be_liberal=0` 和 SYN_SENT 超时 `120s`，并配置隔离的 INVALID DROP 规则。

旧半开记录的制造方式是：SYN 先经过路由器 SNAT 和 conntrack 确认，再被服务端 INPUT 精确丢弃。移除这条测试 DROP 后才开始重连。测试要求 conntrack 正反向地址/端口、初始状态和 seed DROP 计数均符合预期，避免用尚未确认的临时记录假装已建立 NAT 状态。

| 旧状态与新尝试 | 首轮结果 | 关键证据 |
| --- | --- | --- |
| `ESTABLISHED`，ISN 从 `0x70000000` 到 `0x10000000` | 通过 | 同端口完成握手和数据回显；最终 ESTABLISHED；INVALID 增量 0 |
| `SYN_SENT`，ISN 从 `0x10000000` 到 `0x70000000` | 通过 | 同端口完成握手和数据回显；最终 ESTABLISHED；INVALID 增量 0 |
| `SYN_SENT`，ISN 从 `0x70000000` 到 `0x10000000` | **失败** | 5 秒后 `FakeTCP handshake timed out`；20 次正确 SYN-ACK；40 个 INVALID 包；仍为 SYN_SENT |
| 保留上一条失败记录，仅将源端口改为 `7002 → 7402`，继续使用同一新 ISN | 通过 | 约 0.03 秒完成测试子例；握手、数据回显及独立 ESTABLISHED 条目通过 |

失败条目 ID 为 `2124577217`，失败前后及新端口恢复后均相同，状态保持 SYN_SENT。其原向包计数仍为 1，回复方向计数为 0。新端口连接产生独立 ID `2573148815`，状态为 ESTABLISHED。路由器抓包显示新 SYN 和 SYN-ACK 双向转发成功，随后的 ACK 与 72 字节 hello 只出现在路由器入口；FORWARD 的 INVALID DROP 计数增加 40。校验和正确。

首轮工作流结论为 **failure**，因为诊断仍严格要求同端口重连成功，并真实记录了上述反例。新端口对照成功没有覆盖或抵消失败，不能把这次任务描述为“生产缺陷已修复、全部测试通过”。

[原始证据 artifact](https://github.com/astrivin/hysteria/actions/runs/47306639231/artifacts/15826222841) 包含 PCAP、绝对序号解码、conntrack 快照、规则计数和 JSON 结果。ZIP SHA-256：`7a7c39d2f5fe1d9c254d91139fe3347735d21cbd708f1a0a509a61b1293647db`。

### 同端口在旧记录过期后恢复

补充诊断提交 [`a7ed0ed1964702f9329c3989590d68c600731b46`](https://github.com/astrivin/hysteria/commit/a7ed0ed1964702f9329c3989590d68c600731b46) 的 [Actions 47307511197](https://github.com/astrivin/hysteria/actions/runs/47307511197) 重复得到相同结果：两个正对照通过，倒退 ISN 的旧 SYN_SENT 用例失败，换端口立即恢复。

随后只对私有测试路由器中那一条旧记录执行精确的 `conntrack -U ... --timeout 3`，核对地址、端口、ID、SYN_SENT 状态均保持不变，只有剩余 TTL 缩短。约 `3.087s` 后，轮询明确观察到原 tuple 的记录数为 0。此后不重启服务端，使用相同 `7001 → 7401` 端口和相同客户端 ISN `268435456`，再次握手及 60 字节原样回显通过；服务器 ISN 也仍为 `459485569`。

这验证了相同端点在旧网络状态消失后恢复。**测试人为缩短了一条记录的 TTL，并没有等待或验证默认 120 秒超时的实际时长，也没有测量手机或运营商的超时。** 没有删除或清空 conntrack，亦未修改宿主或生产网络参数。conntrack 的数值 ID 可以被复用；过期判断以实际观察到 0 条记录为准。

补充工作流仍为 **failure**，因为原失败条件仍被严格记录；`fresh_tuple_recovery` 和 `expired_tuple_recovery` 分别通过。第二轮 [原始证据 artifact](https://github.com/astrivin/hysteria/actions/runs/47307511197/artifacts/15826288712) 的 ZIP SHA-256 为 `2629137cf09d5346543e1193c306d7d2682eec925cbc6e3657226a86d22e9edd`。

## 为什么先修正配置和文档

原 `FAKETCP.md` 将省略 `localAddr` 与固定 `":6666"` 并列作为移动网络切换建议，这没有充分说明固定四元组复用的恢复边界。本次修正该建议，不改变协议、固定端口语义或防火墙生命周期。

当前默认动态端口已提供相应恢复途径。udp2raw 的[恢复说明](https://github.com/wangyu-/udp2raw/blob/bc148ce0c736450cb52f05475122bad32f230192/README.md#L41-L44)同样使用重连换源端口，并明确说明 [`--source-port` 会禁用该行为](https://github.com/wangyu-/udp2raw/blob/bc148ce0c736450cb52f05475122bad32f230192/README.md#L112-L114)。其[客户端实现](https://github.com/wangyu-/udp2raw/blob/bc148ce0c736450cb52f05475122bad32f230192/client.cpp#L138-L195)也在新连接中生成随机 ISN。

没有实证支持现在增加跨连接 ISN 缓存、跨进程状态或新的 FIN/RST 关闭协议。它们需要额外验证；现有 OUTPUT RST DROP 规则也意味着直接构造一个普通 RST 未必能够发出去。修改本机全局 conntrack 参数不能清除运营商设备状态，也不属于本次修正。

## 手机上的最小验证

1. 保持其他配置不变，将 `localAddr: ":6666"` 改为 `localAddr: ":0"`，或删除该项；正常停止并重启客户端一次。
2. 使用移动数据正常访问，再按平时会触发问题的方式待机、唤醒。首次验收做两三次日常访问即可，无需重新跑压力测试。
3. 若恰好正处于故障，不先开飞行模式，改成端口 `0` 后重启并访问同一节点。若立即恢复，就进一步支持固定连接 tuple 的旧状态判断。
4. 如果仍然失败，保留当时连续几条重连错误及本地源端口；区分 `TCP handshake timed out`、`FakeTCP handshake timed out` 和后续 QUIC 错误。后续再据此做短时、精确端点的双端抓包；不需要先清空防火墙或 conntrack。

本次没有在用户的生产服务器或手机上运行命令。特权测试全部在 GitHub 临时 runner 的私有 mount/network/PID namespace 内执行，未修改生产主机的网络设置。
