---
title: "不用打开远程桌面，也能做设备巡检？ToDesk CLI 自动化运维实测"
date: "2026-12-26 10:20:34"
updated: "2026-12-26 10:47:12"
permalink: "posts/2026/12/26/不用打开远程桌面也能做设备巡检todesk-cli-自动化运维实测/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/12/26/不用打开远程桌面也能做设备巡检todesk-cli-自动化运维实测/"
article_id: "ad9a5034-8bac-4c96-aca7-1c6018b0d164"
description: "不打开远程桌面，用 ToDesk CLI 5.5.1.0 也能做设备巡检：命令行查客户端状态、导出 120 台设备 JSON 清单，交给 DeepSeek Harness 自动生成巡检报告；再用 PowerShell 脚本配合 Windows 任务计划程序实现无人值守定时巡检，并实测用 term 建立跨设备远程终端读取系统信息。"
tags: ["ToDesk CLI", "自动化运维", "设备巡检", "AI Agent", "PowerShell"]
cover: "/var/lib/aimagician/artifacts/covers/ad9a5034-8bac-4c96-aca7-1c6018b0d164/c8098e8d-60ca-4e35-8599-aea494a5a6c7/cover.png"
imgTop: false
---

以前管理远程电脑，通常需要先打开远程控制软件，找到对应设备，再连接进去查看运行状态。如果需要管理的设备比较多，重复操作就会变得很麻烦。尤其是设备分布在不同地点时，逐台检查、记录在线状态、整理异常信息，实际上会占用不少时间。

最近我拿到了 ToDesk CLI 5.5.1.0，决定实际测试一下：能不能不打开图形化远程桌面，直接通过命令行管理设备？能不能让 AI 自己调用 CLI 完成巡检？再进一步，能不能设置定时任务，让电脑在无人手动操作的情况下自动生成巡检报告？

这次测试使用 Windows 11 作为主控电脑，结合 ToDesk CLI、DeepSeek Harness 和 PowerShell，完成了从基础命令、设备清单查询，到 AI 自动生成报告和无人值守定时巡检的一系列测试。

![ToDesk CLI × AI 远程巡检自动出报告](https://iili.io/pU3txo44.png)

## 一、先确认 CLI 是否真的能用

本次使用的主控电脑已经安装 ToDesk 客户端，CLI 程序位于：

`E:\YINGYONG\ToDesk\todesk-cli.exe`

首先通过 Windows CMD 检查程序是否能够正常调用。

执行：
```plaintext
where todesk-cli
todesk-cli version
```

实际返回的 CLI 版本为 5.5.1.0。

接着查看完整帮助：
```plaintext
todesk-cli --help
```

从帮助文档可以看到，CLI 并不只是一个简单的状态查询工具，而是包含多个功能模块：

- version：查询 CLI 版本
- echo：测试与主程序通信
- status：检查本机服务、网络和登录状态
- user info：查询当前登录用户信息
- device：设备管理及连接
- term：远程终端会话管理
- lterm：本机终端会话管理

同时支持 `--json` 参数，让部分命令以标准 JSON 格式输出，方便后续脚本和 AI 读取。

![图1：CLI 安装路径、where 查询和 5.5.1.0 版本结果](https://iili.io/fkq6HJd5.png)

*图1：CLI 安装路径、where 查询和 5.5.1.0 版本结果*

![图2：完整 CLI 帮助文档，突出 COMMANDS 和 GLOBAL OPTIONS](https://iili.io/8EiPGPMP.png)

*图2：完整 CLI 帮助文档，突出 COMMANDS 和 GLOBAL OPTIONS*

接下来测试 CLI 与客户端之间的通信：
```plaintext
todesk-cli echo hello
todesk-cli status
```

实际测试结果：

| 检查项目 | 返回结果 |
| --- | --- |
| CLI 版本 | 5.5.1.0 |
| 客户端版本 | 5.5.1.0 |
| 登录状态 | true |
| 网络状态 | connected |
| 系统 | Windows 11 64-bit |
| 后台服务 | running |

`echo hello` 正常返回，状态查询也没有报错。

这说明 CLI 已经能够正常调用，并且可以获取当前客户端的运行信息。

## 二、一条命令查询设备，120台设备是什么情况？

确认 CLI 正常后，开始测试设备管理能力。

先执行普通设备列表：
```plaintext
todesk-cli device list
```

随后使用 JSON 格式：
```plaintext
todesk-cli device list --json
```

两种输出方式有明显区别。

普通列表更适合人工查看，而 JSON 输出保留了设备 ID、设备名称、平台和在线状态等结构化字段，方便程序继续处理。

![图3：普通设备列表，展示设备名称、ID、平台和在线状态](https://iili.io/mAF1qNgh.png)

*图3：普通设备列表，展示设备名称、ID、平台和在线状态*

![图4：JSON 格式设备列表](https://iili.io/uDw2osXG.png)

*图4：JSON 格式设备列表*

为了验证数据能否真正导出，还进行了文件保存测试：
```plaintext
mkdir E:\ToDesk-CLI-Test

todesk-cli device list --json > E:\ToDesk-CLI-Test\devices.json

notepad E:\ToDesk-CLI-Test\devices.json
```

执行后，E 盘测试目录中成功生成了 `devices.json`，并且可以直接用记事本打开。

这一步很重要。CLI 不仅能把设备状态显示在命令行里，还能将数据保存为文件，供 PowerShell、Python 或 AI 工具继续分析。

![图5：JSON 导出命令和实际打开的 devices.json 文件](https://iili.io/wMGEnoFZ.png)

*图5：JSON 导出命令和实际打开的 devices.json 文件*

随后，让 DeepSeek Harness 使用 CLI 获取当前账号下的完整设备清单。

本次实际巡检共获取到 120 台设备。

统计结果如下：

| 设备状态 | 数量 | 占比 |
| --- | --- | --- |
| 在线 | 16 台 | 13.30% |
| 离线 | 104 台 | 86.70% |
| 合计 | 120 台 | 1 |

从平台分布来看：

| 平台 | 设备数量 |
| --- | --- |
| Windows | 85 |
| Android | 21 |
| iOS | 6 |
| macOS | 4 |
| HarmonyOS PC | 2 |
| HarmonyOS 移动端 | 2 |

这 120 台设备并不是全部处于在线状态，实际在线设备只有 16 台。

这里需要说明，离线不代表设备故障，也可能只是设备关机或暂时没有联网。CLI 能够提供的是当前设备在线状态，而不是对设备故障原因作出判断。

对于需要管理大量设备的用户来说，这样的结构化清单已经具有实际价值，不需要逐台打开客户端检查。

![图6：AI 读取设备列表、活动远控连接及设备清单导出结果](https://iili.io/P1NBY5dw.png)

*图6：AI 读取设备列表、活动远控连接及设备清单导出结果*

## 三、让 AI 自己调用 ToDesk CLI

前面的操作仍然需要人工输入命令。

如果能让 AI 直接理解自然语言需求，自主调用 CLI 查询设备状态，操作方式就会简单很多。

这次使用的是 DeepSeek Harness。

测试时没有让 AI 只提供命令教程，而是直接要求它检查本机 CLI 是否安装、读取帮助文档，并实际调用相关命令。

测试提示词如下：

> 你现在是一名远程设备运维助手，请使用本机安装的 ToDesk CLI 完成一次自动化设备巡检。
>
> 首先检查本机是否已经安装 ToDesk CLI，以及是否可以正常调用。
>
> 如果已经安装，请先查看 CLI 帮助文档，再自行调用相关命令，检查客户端运行状态、当前账号及设备列表，并告诉我哪些设备在线、哪些设备离线。
>
> 请实际执行命令，而不是仅提供操作教程。
>
> 只进行查询操作，不要修改系统配置，不要发起远程控制连接。

这次测试主要验证两个方面：

第一，AI 能不能识别本机已经安装的 CLI，并理解有哪些命令可以使用。

第二，AI 能不能根据用户的自然语言需求，选择合适的命令并整理真实返回结果。

实际测试中，AI 完成了环境检查、客户端状态查询和设备列表读取。

首次检查整个任务用时约 79 秒。

![图7：向 DeepSeek Harness 输入自然语言需求，以及 AI 完成 CLI 环境检查的结果](https://iili.io/64bW4jM1.png)

图7：向 DeepSeek Harness 输入自然语言需求，以及 AI 完成 CLI 环境检查的结果

接着进一步测试，让 AI 不只是查询状态，而是直接生成完整的巡检报告。

这次给出的任务要求包括：

1. 检查 CLI 版本及客户端运行状态。
1. 使用 JSON 获取设备列表。
1. 统计设备总数、在线数量和离线数量。
1. 分别列出每台设备名称及在线状态。
1. 单独标注离线设备和异常信息。
1. 整理成中文 Markdown 报告。
1. 保存到指定目录。

指定保存位置：

`E:\ToDesk-CLI-Test\AI-Inspection-Report.md`

这次 AI 从自然语言任务到报告生成，实际用时约 143 秒。

最终成功生成 Markdown 巡检报告，包含巡检时间、CLI 路径、客户端状态、设备总数、在线数量、离线数量及设备状态信息。

需要注意，这里的 79 秒和 143 秒分别是整个 AI 任务的完成时间，不是 CLI 单条命令的执行速度。

## 四、PowerShell 自动化巡检：把重复命令交给脚本

如果每次都需要人工打开 CMD，再输入版本、状态和设备列表命令，即使有 AI 帮助，也仍然需要人主动发起任务。

所以接下来又测试了 PowerShell 自动化脚本。

这次在 E 盘建立统一测试目录：

`E:\ToDesk-CLI-Test`

脚本主要完成三项工作：

- 查询 CLI 版本。
- 查询客户端运行状态。
- 获取设备列表 JSON。

每次执行时，自动读取当前时间，并生成一份独立的巡检记录。

实际使用的脚本结构如下：
```plaintext
$ErrorActionPreference = "Stop"

$root = "E:\ToDesk-CLI-Test"
$time = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"
$report = Join-Path $root "Inspection_$time.txt"

$cli = (Get-Command todesk-cli -ErrorAction Stop).Source

"ToDesk CLI Inspection Report" |
    Out-File $report -Encoding utf8

"Time: $(Get-Date)" |
    Out-File $report -Append -Encoding utf8

foreach ($item in @(
    @{Title="CLI Version"; Args=@("version")},
    @{Title="Client Status"; Args=@("status")},
    @{Title="Device List"; Args=@("device","list","--json")}
)) {
    "`n===== $($item.Title) =====" |
        Out-File $report -Append -Encoding utf8

    $arguments = $item.Args
    $result = & $cli @arguments 2>&1
    $exitCode = $LASTEXITCODE

    $result |
        Out-File $report -Append -Encoding utf8

    "Exit code: $exitCode" |
        Out-File $report -Append -Encoding utf8
}
```

脚本运行命令：
```plaintext
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "E:\ToDesk-CLI-Test\inspection.ps1"
```

这里的 `ExecutionPolicy Bypass` 仅用于本次 PowerShell 进程，没有永久修改系统执行策略。

实际运行后，脚本成功调用 CLI，并生成了带时间戳的 TXT 巡检报告。

报告中记录了命令执行结果和退出代码，方便后续检查。

![图8：PowerShell 中创建巡检脚本的完整代码](https://iili.io/ryTq7wFQ.png)

*图8：PowerShell 中创建巡检脚本的完整代码*

![图9：脚本生成的 TXT 文件及报告具体内容](https://iili.io/VCK8FfiY.png)

*图9：脚本生成的 TXT 文件及报告具体内容*

## 五、无人值守定时巡检：关闭操作窗口后还能运行吗？

脚本自动化完成后，又进行了进一步测试。

这次不再手动启动 PowerShell 脚本，而是通过 Windows 任务计划程序创建定时任务。

测试要求是每隔一分钟执行一次巡检。

创建任务使用的命令：
```plaintext
schtasks /create /tn "ToDesk-CLI-Test" /tr "powershell.exe -NoProfile -ExecutionPolicy Bypass -File E:\ToDesk-CLI-Test\inspection.ps1" /sc minute /mo 1 /it /f
```

然后查询任务状态：
```plaintext
schtasks /query /tn "ToDesk-CLI-Test" /v /fo list
```

任务创建成功后，按照测试步骤关闭当前 PowerShell 窗口，让 Windows 自己按照计划执行脚本。

等待期间没有手动重复输入巡检命令。

随后重新打开 E 盘测试目录，发现已经自动生成多份不同时间的巡检报告。

本次实际生成了 7 份报告，时间分别为 15:33 至 15:39，基本符合每分钟执行一次的预期。

任务计划程序查询结果显示，上次运行结果为 0，代表任务执行成功。

![图10：创建每分钟执行一次的 Windows 定时任务](https://iili.io/88LLhJZp.png)

*图10：创建每分钟执行一次的 Windows 定时任务*

![图11：查询任务状态、运行时间和上次运行结果](https://iili.io/rrBzjyd9.png)

*图11：查询任务状态、运行时间和上次运行结果*

![图12：文件夹中自动生成的 7 份不同时间的巡检报告](https://iili.io/kEpAjwY1.png)

*图12：文件夹中自动生成的 7 份不同时间的巡检报告*

测试结束后，还专门删除了临时定时任务：
```plaintext
schtasks /delete /tn "ToDesk-CLI-Test" /f
```

删除成功，避免临时任务一直在后台运行。

需要说明的是，本次测试验证的是 Windows 保持开机、用户保持登录、ToDesk 后台运行时的定时巡检能力。没有验证关机、注销或系统睡眠状态下的运行能力，也没有进行整夜连续巡检。

但至少在本次测试条件下，已经证明：不需要一直打开命令行窗口，Windows 任务计划程序也能定时调用 ToDesk CLI 并生成报告。

## 六、进一步测试：CLI 能不能直接建立另一台电脑的远程终端？

前面的测试主要集中在本机 CLI 调用、设备列表和自动化巡检。

为了进一步验证远程运维能力，又增加了 A、B 两台 Windows 电脑的跨设备测试。

这次没有继续使用原先计划的Mac，而是根据实际设备情况，将朋友的 Windows 电脑作为 B 电脑。

测试环境：

| 设备 | 用途 |
| --- | --- |
| A 电脑 | Windows 11，主控端 |
| B 电脑 | Windows，被控端 |
| A 端 CLI | 5.5.1.0 |
| B 端 ToDesk | 5.3.4.0 |

B 电脑的设备 ID 在测试记录中已经确认，正式公开图片时会进行脱敏处理。

首先查看远程终端帮助：
```plaintext
todesk-cli term --help
```

帮助信息确认支持：

- new：新建远程终端会话
- attach：接入已有会话
- list：列出远程终端会话
- has：查询会话是否可接入
- rename：重命名会话
- kill：结束会话

这说明 CLI 除了管理设备列表，还提供了远程终端会话管理能力。

![图13：term --help 完整帮助文档](https://iili.io/qqA2os6D.png)

*图13：term --help 完整帮助文档*

测试过程中并不是一次就成功。

最初遇到了远程终端请求错误码 10016，以及会话名称重复、旧会话清理等问题。

期间通过查询设备状态、会话列表、帮助文档，以及检查 A、B 两端的客户端版本，逐步排查。

后来成功结束旧的 CLI-Test-01 会话，再创建新的 CLI-Test-02。

最终，A 电脑成功建立到 B 电脑的远程终端会话。

![图14：B 电脑远程连接状态和 CLI-Test-02 创建过程](https://iili.io/wXkegW2D.png)

*图14：B 电脑远程连接状态和 CLI-Test-02 创建过程*

进入远程终端后，显示的是 Windows PowerShell 5.1。

为了确认连接的确实是 B 电脑，而不是 A 电脑本机，又执行了：
```plaintext
hostname
whoami
```

返回结果确认主机名为 WenJGo，账户为 B 电脑上的管理员账户。

至此，远程终端连接已经建立成功。

![图15：补充截图，hostname 和 whoami 的实际返回结果](https://iili.io/Ka7QauQM.png)

*图15：补充截图，hostname 和 whoami 的实际返回结果*

随后又在 B 电脑的远程 PowerShell 中读取了系统信息。

包括：
```plaintext
Get-ComputerInfo |
    Select-Object WindowsProductName, WindowsVersion, OsBuildNumber

Get-PSDrive -PSProvider FileSystem
```

实际读取到 B 电脑的系统版本及 C、D 两个磁盘的容量情况。

接下来还读取了 CPU、内存、GPU 和网络信息。

CPU 信息：

- 处理器：Intel Core i5-13490F
- 物理核心：10
- 逻辑处理器：16
- 截图显示的当前负载：7%

内存信息：

- 总内存：31.84 GB
- 可用内存：16.41 GB

GPU 信息中识别到了 NVIDIA GeForce RTX 4060 Ti。

网络部分则读取到了网络接口、IPv4 地址、网关和连接状态。

![图16：B 电脑系统版本、磁盘、CPU 和内存读取结果](https://iili.io/MNojQqWN.png)

*图16：B 电脑系统版本、磁盘、CPU 和内存读取结果*

![图17：GPU 显卡及网络配置读取结果](https://iili.io/j87D1EgM.png)

*图17：GPU 显卡及网络配置读取结果*

这部分测试进一步证明，CLI 可以建立跨设备远程终端会话，并通过远程 PowerShell 获取被控电脑的实际系统信息。

不过，这些系统命令是本次测试人员在远程终端中手动执行的，还没有证明 DeepSeek Harness 能够自主接管交互式远程终端完成整套运维任务。因此，两种能力需要区分。

## 七、这次 ToDesk CLI 实测，到底完成了哪些事情？

把整个测试过程整理下来，可以分成几个层次。

| 测试内容 | 实际结果 |
| --- | --- |
| CLI 安装和版本查询 | 通过 |
| CLI 与客户端通信 | 通过 |
| 客户端状态及账号查询 | 通过 |
| 设备列表查询 | 通过 |
| JSON 结构化输出 | 通过 |
| JSON 文件导出 | 通过 |
| 120 台设备状态统计 | 通过 |
| AI 自动调用 CLI 巡检 | 有实际结果 |
| AI 生成 Markdown 报告 | 通过 |
| PowerShell 自动化巡检 | 通过 |
| Windows 定时无人值守巡检 | 通过 |
| 自动生成 7 份报告 | 通过 |
| 临时定时任务清理 | 通过 |
| 跨设备远程终端建立 | 通过 |
| 远程读取系统信息 | 通过 |

从这次实际体验来看，ToDesk CLI 的价值不只是少敲几条命令。设备数量较少时，人工打开客户端检查也能完成工作。但当设备数量增加，或者需要重复执行相同的巡检任务时，CLI 的优势就比较明显了。

一方面，命令行可以把设备数据交给脚本处理；另一方面，AI 可以根据自然语言要求调用 CLI，并把原本需要人工整理的数据转换成报告。再结合 Windows 自带的任务计划程序，就能把查询、记录和报告生成串成一套自动化流程。

**总结**

这次 ToDesk CLI 实测，已经从最初的版本查询和设备列表，逐步完成了 AI 调用、120 台设备巡检、PowerShell 自动化、定时无人值守，以及跨设备远程终端验证。其中最有实际意义的，是让 AI 不再只是回答运维问题，而是能够通过本机 CLI 获取真实设备数据，并根据返回结果生成巡检报告。

对于需要管理多台电脑的用户来说，这种工作方式值得关注。不必每次都打开远程桌面，也不必人工重复检查每一台设备。把命令行、脚本和 AI 结合起来，远程设备管理就有了更多自动化的可能。

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
