# CS305 项目测试运行手册

两个终端：**终端 1** 跑控制器，**终端 2** 跑 Mininet。

> **项目根目录：** `~/CS305-2026Spring-Project`  
> **运行测试统一命令：**  
> `sudo env "PATH=$PATH" python test_network.py # share the PATN env with sudo user`

---

## 核心约定

| 场景 | 终端 2 | 终端 1 |
|------|--------|--------|
| 换一大项测试 | `exit` → `sudo mn -c` → 新脚本 | **请重启 controller**（见 §1） |
| 同一测试内多次 `link`/`switch` | 可只 `sudo mn -c` 再进 | 可保持运行 |
| 改代码 / 换防火墙规则 | `sudo mn -c` | **请重启 controller** |

**为何换大项要重启 controller？** `sudo mn -c` 不清理控制器内存；连续测试可能导致 h1 显示 `0.0.0.0`、`pingall` 全丢包。换 DHCP / switching / firewall / complex 前请在 **终端 1 重启 controller**。

**Mininet：** 用 `exit` 退出 CLI，勿 Ctrl+Z。  
**防火墙规则：** `firewall.py` 读 `firewall_rules.json`（由 `firewall_rule.json` 或 `firewall_rule_complex.json` 复制而来；**复制后须重启 controller**）。

---

## 1. 启动 controller（终端 1）

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project
sudo mn -c
osken-manager --observe-links controller.py
```

---

## 2. DHCP

**换本项前：请在终端 1 重启 controller。**

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/dhcp_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py # share the PATN env with sudo user
```

```bash
h1 ifconfig
h2 ifconfig
exit
```

**期望：** IP 在 `192.168.1.2`–`192.168.1.100`。不要用 `pingall`。

### 2.1 Bonus：DHCP 租约期限与过期回收

实现要点（代码位置，便于写报告）：

| 功能 | 位置 |
|------|------|
| 可配置租约 `lease_time`、OFFER/ACK 的 option 51 | `dhcp.py` → `Config` / `assemble_offer` / `assemble_ack` |
| 租约内同 MAC 复用 IP；续租不推迟服务端过期 | `dhcp.py` → `_allocate_new_ip`、`_is_dhcp_renewal` |
| 到期删除 `allocated_ips` / `lease_record` | `dhcp.py` → `clean_expired_lease()` |
| 每 5 秒轮询清理 + 倒计时日志 | `controller.py` → `DHCP_LEASE_CLEANUP_INTERVAL`、`_dhcp_lease_cleanup_loop` |

**演示前配置（必做）：**

1. 在 `dhcp.py` 的 `Config` 中设置短租约，例如 `lease_time = 10`（秒）。仅测基础 DHCP、不需要看过期时可用 `3600`。
2. **保存后重启终端 1 的 controller**（不重启则仍用旧租约秒数）。
3. 终端 2 每次演示前 `sudo mn -c`，再跑 `tests/dhcp_test`。

启动 controller 后，终端 1 应出现类似：

```text
DHCP bonus: lease_time=10s, cleanup every 5s (expect CLEAN ~15s after ACK)
```

---

#### 步骤 A：基础分配仍正常（与 §2 相同）

**终端 1：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project
sudo mn -c
osken-manager --observe-links controller.py
```

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/dhcp_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py
```

```bash
h1 ifconfig
h2 ifconfig
```

**期望：** 两台 IP 均在 `192.168.1.2`–`192.168.1.100`（常见 h1→`.2`，h2→`.3`）。不要用 `pingall`。

---

#### 步骤 B：租约内复用同一 IP（续租 / 重新 dhclient）

仍在 Mininet CLI，**不要先等 15 秒**：

```bash
h1 ifconfig h1-eth0
h1 cmdkill dhclient 2>/dev/null; true
h1 cmd -- dhclient -v h1-eth0
h1 ifconfig h1-eth0
```

**期望：**

- 两次 `ifconfig` 中 IPv4 **相同**
- 终端 1 有 `[DHCP SUCCESS] Sent DHCP ACK`，**没有** `[DHCP CLEAN]`

---

#### 步骤 C：等待过期回收（Bonus 核心）

记下 h1 的 IP 后，**在 CLI 中安静等待约 12～15 秒**（`lease_time` + 最多一轮 5s 清理间隔）。**不要**在此时 Ctrl+C 关掉 controller。

观察 **终端 1**：

1. 等待期间周期性出现：`DHCP leases: N active, soonest expires in Xs`（倒计时到 0）
2. 随后出现：

```text
[DHCP CLEAN] Lease expired, recycle MAC:... IP:192.168.1.x
DHCP lease cleanup: recycled 1 binding(s)
```

h1、h2 各有一条 CLEAN 时，可能相隔几秒（脚本启动时分别为两台分配过租约）。

**说明：** 回收的是**控制器侧** MAC↔IP 绑定；主机上 `ifconfig` 可能仍显示旧 IP，直到再次 `dhclient`。

---

#### 步骤 D：过期后重新申请

```bash
h1 cmdkill dhclient 2>/dev/null; true
h1 cmd -- dhclient -v h1-eth0
h1 ifconfig h1-eth0
```

**期望：** 仍能拿到 `192.168.1.2`–`192.168.1.100` 内合法地址；终端 1 再次出现 OFFER/ACK 日志。

---

#### 可选：抓包验证 option 51（报告截图用）

在**第三个终端**（Mininet 已启动后）：

```bash
sudo tcpdump -i h1-eth0 -n -v 'udp port 67 or udp port 68' -c 15
```

CLI 中：

```bash
h1 cmdkill dhclient 2>/dev/null; true
h1 cmd -- dhclient -v h1-eth0
```

在 tcpdump 中查看 **DHCP Offer / ACK** 的 `Option 51 (Lease Time)`，应与 `dhcp.py` 里 `lease_time` 一致（演示为 **10**）。

---

#### 演示结束后

- 将 `dhcp.py` 中 `lease_time` 改回 `3600`（若日常不再演示 Bonus）。
- 换测 switching / firewall 前：**重启 controller** + `sudo mn -c`。

---

#### 常见问题

| 现象 | 处理 |
|------|------|
| 一直等不到 `[DHCP CLEAN]` | 确认 `lease_time=10` 且**已重启 controller**；步骤 C 需空等 **≥12s**，勿过早 Ctrl+C |
| 启动日志仍显示 `lease_time=3600s` | 未保存 `dhcp.py` 或未重启 controller |
| 有 ACK 但从不出现 `DHCP leases: ...` | 租约尚未写入（检查是否先有 OFFER→ACK）；或 controller 非本仓库代码 |
| 步骤 B IP 变了 | 可能已过期；先完成步骤 B 再执行步骤 C |
| 想用 3600s 租约做基础测试 | 可以；过期回收需等待约 1 小时，不适合 Lab Demo |

---

## 3. Switching 基础（三角形）

**换本项前：请在终端 1 重启 controller。**

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/switching_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py # share the PATN env with sudo user
```

```bash
pingall
link s1 s2 down
link s1 s3 down
link s1 s3 up
link s1 s2 up
exit
```

**期望：** 开头 `pingall` → `0% dropped`；断 s1–s2 仍通；双断后 h1 隔离；恢复后仍 `0% dropped`。链路变化看 **终端 1** 路径打印（非每次 pingall）。

**自检：** 终端 1 出现 `h1(10.0.0.1)`，而非 `h1(0.0.0.0)`。

### 3.1 Bonus：多种最短路径算法（`CS305_ROUTING`）

**换算法前：请在终端 1 重启 controller**（`sudo mn -c` 后再起 Mininet）。

支持：`dijkstra`（默认）、`bellman-ford`、`bfs`、`networkx`。无权拓扑上边权均为 1，**四种算法路径与 distance 应一致**；演示重点是切换算法后 `pingall` 仍 0% 丢包，且终端 1 日志标明当前算法。

**终端 1 示例（Bellman-Ford）：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project
sudo mn -c
export CS305_ROUTING=bellman-ford
osken-manager --observe-links controller.py
```

启动时应看到：`Routing algorithm: bellman-ford (...)`。

**终端 2：** 仍用 `tests/switching_test`（与 §3 相同）：

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/switching_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py
```

```bash
pingall
exit
```

**期望：**

- `pingall` → `0% dropped`
- 终端 1：`Host pair paths (routing=bellman-ford):`，且 h1→h2 为 `h1 -> s1 -> s2 -> h2, distance=3`（与 Dijkstra 相同）

**对比演示（建议 Demo 做两轮）：**

| 轮次 | 终端 1 |
|------|--------|
| A | `export CS305_ROUTING=dijkstra` → 重启 controller → switching_test → `pingall` |
| B | `export CS305_ROUTING=networkx`（或 `bfs`）→ **重启 controller** → `sudo mn -c` → 再跑 switching_test → `pingall` |

可选：在 CLI 执行 `link s1 s2 down` / `up`，确认终端 1 路径随拓扑变化且仍连通（与 §3 相同）。

**未设置环境变量时** 使用默认 `dijkstra`，与必修课行为一致。

---

## 4. Firewall 基础

**换本项前：请在终端 1 重启 controller，并加载 basic 规则：**

```bash
cd ~/CS305-2026Spring-Project
cp firewall_rule.json firewall_rules.json
osken-manager --observe-links controller.py
```

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/firewall_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py # share the PATN env with sudo user
```

脚本自动测 4 项；或 CLI：

```bash
h1 ping -c 2 192.168.117.3
h1 ping -c 2 192.168.117.4
exit
```

**期望：** h1→h2 失败；h1→h3 成功。

---

## 5. Complex Test

### 5.0 初始拓扑

7 交换机环：`s1 — s2 — s3 — s4 — s5 — s6 — s7 — s1`，`h_i` 仅连 `s_i`（14 节点 / 14 边）。

![Complex 初始拓扑](img/topo_init.png)

```text
h1 s1  h2 s2  h3 s3  h4 s4  h5 s5  h6 s6  h7 s7
s1 s2  s2 s3  s3 s4  s4 s5  s5 s6  s6 s7  s7 s1
```

---

### 5.1 阶段 A — Switching（先不测 firewall）

**换本项前：请在终端 1 重启 controller**（无需 complex 规则；basic 规则不匹配 `10.0.0.x`，不影响 pingall）。

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/complex_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py # share the PATN env with sudo user
```

等待 ~11 s 后进 CLI，**整段复制**（仅开头 `pingall` 一次）：

```bash
pingall
link s4 s5 down
link s4 s5 up
sh ovs-ofctl show s1
sh ovs-ofctl mod-port s1 2 down
sh ovs-ofctl mod-port s1 2 up
switch s3 stop
switch s3 start
link h1 s1 down
link h1 s1 up
exit
```

#### 各操作后终端 1 应有输出（对照）

**基线（启动 + arping 完成后）**

```text
Topology (networkx): 14 nodes, 14 edges
s1 to s7: s1 -> s7, 1 edges
h1 to h5: h1 -> s1 -> s7 -> s6 -> s5 -> h5, distance=5
```

`pingall` → `0% dropped` (42/42)

---

**`link s4 s5 down`**

```text
Topology (networkx): 14 nodes, 13 edges    # 少 s4-s5 边
s4 to s5: s4 -> s3 -> s2 -> s1 -> s7 -> s6 -> s5, 6 edges
h4 to h5: h4 -> s4 -> s3 -> s2 -> s1 -> s7 -> s6 -> s5 -> h5, distance=8
s1 to s7: s1 -> s7, 1 edges               # 不变
```

连通仍正常（绕环）；不必再 pingall。

---

**`link s4 s5 up`**

路径恢复为基线（`s4 to s5: s4 -> s5, 1 edges`，14 edges）。

---

**`sh ovs-ofctl mod-port s1 2 down`**（断 s1–s2 端口）

```text
s1 to s2: s1 -> s7 -> s6 -> s5 -> s4 -> s3 -> s2, 6 edges   # 原 1 edge
h1 to h2: h1 -> s1 -> s7 -> ... -> s2 -> h2, distance=8
```

其余 host 对仍可达。

---

**`sh ovs-ofctl mod-port s1 2 up`**

`s1 to s2` 恢复为 `s1 -> s2, 1 edges`。

---

**`switch s3 stop`**

```text
Topology: s3 及 h3 相关边消失；交换机环在 s3 处断开
```

h3 与其他 host 不通；其余 host 在剩余弧段上仍可能互通。

---

**`switch s3 start`**（等数秒 LLDP）

拓扑与路径恢复基线。

---

**`link h1 s1 down`**

h1 孤立；凡经 h1 的路径在控制器中消失或不可达。

---

**`link h1 s1 up`**

h1 相关路径恢复。

---

### 5.2 阶段 B — Firewall（switch 演示 **之后** 再载入规则）

**终端 2 完成阶段 A 并 `exit` 后：**

**请在终端 1 重启 controller，并载入 complex 规则：**

```bash
cd ~/CS305-2026Spring-Project
cp firewall_rule_complex.json firewall_rules.json
osken-manager --observe-links controller.py
```

规则：**deny** `10.10.0.1 → 10.10.0.5` icmp（须配合 `10.10.0.x` 地址）。

**终端 2：**

```bash
conda activate cs305
cd ~/CS305-2026Spring-Project/tests/complex_test
sudo mn -c
sudo env "PATH=$PATH" python test_network.py --firewall # share the PATN env with sudo user
```

CLI：

```bash
pingall
h1 ping -c 2 10.10.0.5
h1 ping -c 2 10.10.0.3
h2 ping -c 2 10.10.0.5
exit
```

**期望：**

| 测试 | 结果 |
|------|------|
| `pingall` | **41/42**（仅 h1→h5 被 deny） |
| h1 → 10.10.0.5 | 失败 |
| h1 → 10.10.0.3 | 成功 |
| h2 → 10.10.0.5 | 成功 |

> 旧 `firewall_rule.json`（192.168.117.x）在阶段 A 不影响 complex，因 IP 网段不同。

---

## 6. Lab 15 演示顺序

| 顺序 | 内容 | 终端 2 换项前 |
|------|------|----------------|
| 1 | DHCP | 终端 1 重启 controller |
| 2 | Switching basic | 终端 1 重启 controller |
| 3 | Complex 阶段 A（switching） | 终端 1 重启 controller |
| 4 | Complex 阶段 B（firewall） | 终端 1 重启 + `cp firewall_rule_complex.json firewall_rules.json` |
| 5 | Firewall basic | 终端 1 重启 + `cp firewall_rule.json firewall_rules.json` |

---

## 7. 常见问题

| 现象 | 处理 |
|------|------|
| DHCP 后 switching 全丢包 | 换项前未在终端 1 重启 controller |
| h1 显示 `0.0.0.0` | 同上 |
| complex 阶段 B 仍 42/42 | 未 cp complex 规则或未 `--firewall` |
| `link` 后 `net`/`links` 不变 | 正常；看终端 1 拓扑打印 |
| 规则改了不生效 | 终端 1 重启 controller |

---

## 8. 文件索引

| 路径 | 说明 |
|------|------|
| `img/topo_init.png` | Complex 初始拓扑图 |
| `firewall_rule.json` / `firewall_rule_complex.json` | 规则源 |
| `firewall_rules.json` | 运行时规则（cp 后重启 controller） |
| `tests/*/test_network.py` | 各测试脚本 |
