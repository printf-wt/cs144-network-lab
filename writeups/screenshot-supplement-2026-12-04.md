# 课程设计报告补图索引：2026-12-04

本次按课程报告范例补充本机能复现的材料，共新增 12 张图片。
2026-11-25 的三机实验记录继续使用；两位同学本次不方便参与，没有新增三机现场截图。
图片类别、文件时间与 SHA-256 见 [截图校验清单](screenshot-supplement-2026-12-04.json)。

2026-12-04 用户确认：报告采用“原始运行日志＋明确标注的结果展示图”，原生终端截图不再列为待补项。已有终端截图仍可保留使用。本机复现与三机实测分别注明时间、范围和来源。

## 图片类型与来源

- **网页现场截图**：直接在 Chrome 访问真实的 `http://cs144.keithw.org/hello`，保留网址和响应正文。
- **运行记录展示截图**：在 WSL 实际执行命令，保存标准输出、错误输出、退出码和收据，再用浏览器展示原始记录并截图。页面顶部明确标注“实验运行记录回看”；这些图片不是交互终端或三机现场截图。
- **已有测试截图**：2026-11-24 手动截取的终端结果。旧目录名 `-` 反映当时的项目位置，可以保留，不需要为改名重拍。

桌面工具拒绝自动启动指定的终端应用；手动打开的终端也未出现在可操作窗口列表。内置浏览器连接失败后，改用可操作的 Chrome 窗口完成截图。报告直接使用保存的真实日志和展示图，无需为截图再次运行已通过的实验。

## 新增图片

| 实验与用途 | 图片 | 依据 |
|---|---|---|
| Point 0：浏览器访问真实网页 | [网页现场图](check0/screenshots/04-browser-hello-20261204.jpg) | 真实 URL 与 `Hello, CS144!` |
| 环境、仓库来源和版本 | [运行记录图](check0/screenshots/05-environment-20261204.jpg) | Ubuntu、GCC、CMake、Git remote 与提交记录 |
| CMake 配置与应用编译 | [运行记录图](check0/screenshots/06-configure-build-20261204.jpg) | 配置成功、webget 与两个带检查器的全栈应用编译成功 |
| Point 0：手工 HTTP 请求 | [运行记录图](check0/screenshots/07-manual-http-20261204.jpg) | 通过 nc 发送原始请求，服务器返回 200 与实际正文 |
| Point 0：自己的 webget | [运行记录图](check0/screenshots/08-webget-20261204.jpg) | 项目编译出的 webget 访问同一真实网页 |
| Point 0：监听与双向交互 | [运行记录图](check0/screenshots/09-netcat-exchange-20261204.jpg) | 两个真实 nc 进程通过回环 TCP 双向交换文字 |
| 全套官方验收 | [运行记录图](check7/screenshots/03-ctest-all-20261204.jpg) | CTest 40/40，完整输出单独保存 |
| 聊天协议验收 | [运行记录图](check7/screenshots/04-chat-protocol-20261204.jpg) | 8 项协议测试通过 |
| Point 7：本机端点连接 | [运行记录图](check7/screenshots/05-connected-local-20261204.jpg) | C1 主动连接、S1 接受连接的原始日志 |
| Point 7：本机双向聊天 | [运行记录图](check7/screenshots/06-chat-local-20261204.jpg) | 两端各收到对方的一条消息 |
| Point 7：本机双向文件校验 | [运行记录图](check7/screenshots/07-files-local-20261204.jpg) | 每方向 1,048,576 字节，收据、实际文件大小和 SHA-256 相符 |
| Point 7：本机正常关闭 | [运行记录图](check7/screenshots/08-exit-local-20261204.jpg) | 两端退出码均为 0，连接干净关闭，收据已写入 |

本机全栈的两个方向发送不同的测试文件，因此哈希分别与各自原文比较，不要求两个方向的哈希彼此相同。数据通过自己的 TCP/IP 栈、网络接口和 C++ 路由器，外层 UDP 使用回环地址；整个实验在一台 WSL 主机上运行。

## 可以直接复用的测试现场图

| 阶段 | 已有终端截图 |
|---|---|
| Point 0 | [11/11 通过](check0/screenshots/屏幕截图%202026-11-24%20114611.png) |
| Point 1 | [18/18 通过](check1/screenshots/屏幕截图%202026-11-24%20114655.png) |
| Point 2 | [30/30 通过](check2/screenshots/屏幕截图%202026-11-24%20114730.png) |
| Point 3 | [37/37 通过](check3/screenshots/屏幕截图%202026-11-24%20114806.png) |
| Point 5 | [3/3 通过](check5/screenshots/屏幕截图%202026-11-24%20163546.png) |
| Point 6 | [4/4 通过](check6/screenshots/屏幕截图%202026-11-24%20170251.png) |

这些是各阶段构建目标的任务数，与本次完整 CTest 的 40 项范围不同。

## 原始记录和本次修正

Point 0 的命令、响应、netcat 两端结果保存在 [原始记录目录](check0/data/supplement-2026-12-04/)，可打开 [命令与结果 JSON](check0/data/supplement-2026-12-04/commands-and-results.json)。
Point 7 的原始记录在 [补充实验目录](check7/data/supplement-2026-12-04/)，包括 [完整结果](check7/data/supplement-2026-12-04/results.json)、[C1 收据](check7/data/supplement-2026-12-04/C1-receipts.json)、[S1 收据](check7/data/supplement-2026-12-04/S1-receipts.json)、端点日志及两条链路的 pcap。HTML 展示页副本位于各目录的 `views/`，便于复核截图内容。

首轮本机运行已收到正确文件，但 [chat.py](../tools/check7/chat.py) 只等待 C++ 子进程退出 15 秒，尚未结束连接关闭过程就触发超时，未写出最终收据。该轮 [失败记录](check7/data/supplement-2026-12-04/failed-attempt01.json) 和端点异常日志保留；它不计为成功。

修正仅将传输子进程的退出等待改为 90 秒，保持有界等待；没有改动 TCP 协议规则。重跑在约 32 秒完成，双方正常退出且生成收据，聊天与文件校验均通过。修正后聊天协议测试也再次通过。

## 日志复核与可复现命令

以下命令供检查实现或重新开展实验时使用，不是补拍截图的待办。已有结果可直接引用上述日志。

在 Ubuntu 进入当前项目：

```bash
cd "/mnt/d/计算机网络/课程设计/cs144-network-lab"
cmake -S . -B build/wsl -DSANITIZED_APPS=True
cmake --build build/wsl --parallel 4 --target webget tcp_eth_udp_sanitized fun_router_sanitized
build/wsl/apps/webget cs144.keithw.org /hello
```

手工 HTTP 请求：

```bash
printf 'GET /hello HTTP/1.1\r\nHost: cs144.keithw.org\r\nConnection: close\r\n\r\n' | nc -N -w 15 cs144.keithw.org 80
```

双终端交互可在一个终端运行 `nc -l 127.0.0.1 9090`，另一个终端运行 `nc 127.0.0.1 9090`，互相输入文字；实验后两侧 Ctrl+C 退出。

全栈与验收：

```bash
CMAKE_BUILD_PARALLEL_LEVEL=4 ctest --test-dir build/wsl --output-on-failure --parallel 4
python3 tools/check7/test_chat.py
python3 tools/check7/lab.py --sanitized --chat --timeout 150 --output build/my-new-screenshot-run
```

最后一条输出目录必须尚不存在。这是本机自动实验，不是三机联调。

## 三机日志的可用范围

三机部分使用 2026-11-25 已保存的实际记录，不要求为了重新拍图再次组织联调：

| 项目 | 可引用的记录 | 能支持的内容 |
|---|---|---|
| 两侧 UDP 通路 | [A 探测结果](check7/data/three-host-2026-11-25/attempt-01/probe-A-user-reported-passed.json)、[B 探测结果](check7/data/three-host-2026-11-25/attempt-01/probe-B-user-reported-passed.json) | A、B 各三次往返通过，原始记录注明为用户回传 |
| 路由器双向转发 | [原始路由器日志](check7/data/three-host-2026-11-25/attempt-01/router-fullstack.stderr.log)、[观测统计](check7/data/three-host-2026-11-25/attempt-01/router-transfer-observation.json) | 真实路由器记录到两个方向的 TCP 数据；统计包含首部、确认与可能的重传 |
| 双向文件校验 | [接收端回传记录](check7/data/three-host-2026-11-25/attempt-01/three-host-transfer-result.json) | 两份 FILE VERIFIED 均为 1 MiB，SHA-256 与期望原文一致；原片段未单独标记 A/B，继续保留其原顺序 |
| 实验结束与清理 | 上述接收端记录中的退出说明、[本机转发清理记录](check7/data/three-host-2026-11-25/attempt-01/local-bridge-cleanup.json) | 用户确认两端已退出，本机已停止自己启动的转发进程 |

三机聊天的逐条原文和两端完整 `receipts.json` 当时没有回传。本次不补造这些记录；报告中的详细聊天与正常关闭过程可以引用本机复现日志，并注明属于本机实验。若以后需要展示三机聊天原文或逐端退出收据，再从同学机器收集已有文件，或按 [三机说明](check7/peer-setup.md)核对新地址后重跑。

旧版报告范例中的 Lab4 是 `TCPConnection`，我们当前 Checkpoint 4 是网络测量；报告按本项目实际实现与测量内容组织，不将两者视为同一个实验。
