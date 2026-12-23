# kilo stop and continue with new session

## User

kilo中断了 Compaction exhausted: context still exceeds model limits after 3 attempts. Start a new session to continue.

该怎么处理？

## Assistant

我建议你不要急着换模型，也不要先把 Ollama 的 Context 强行提高到 256K。

针对你现在的配置（Mac mini M4 Pro 24GB、Ollama、Qwen 35B IQ3-XXS、Kilo Code），我建议采用 **先恢复当前任务，再改造 Kilo 的上下文管理方式**。

最重要的是：不要让 Kilo 在一个会话中持续读取整个项目、积累所有工具输出，最后依赖 Compaction 救场。

## **一、先恢复当前任务**

Kilo 已经提示：

Plain text`Compaction exhausted:
context still exceeds model limits after 3 attempts.
Start a new session to continue.`

我的建议：

1. 不要继续在旧会话中反复触发 Compaction。
2. 创建一个新 Session。
3. 保留原项目工作区，不要清除文件或 Git 修改。
4. 让新 Session 读取项目分析记录，而不是重新读取全部历史对话。

如果之前已经修改了代码，先检查：

Bash

```
git status
git diff
```

确保没有丢失尚未提交的修改。

## **二、建立项目分析的持久化文件**

建议在项目根目录创建：

Plain text`.kilo/
    project/
        overview.md
        directory-map.md
        architecture.md
        module-index.md
        dependency-graph.md
        current-progress.md`

每个文件的职责：

| 文件 | 内容 |
| --- | --- |
| overview.md | 项目用途、技术栈、构建方法 |
| directory-map.md | 目录结构、各目录职责 |
| architecture.md | 总体架构、核心模块 |
| module-index.md | 模块及关键类、函数索引 |
| dependency-graph.md | 模块依赖和调用关系 |
| current-progress.md | 当前任务、已完成工作、待办事项 |

以后每个新 Session 首先读取这些文件。

注意：这些文件应该是逐步建立和更新的知识库，不是把整个项目代码复制进去。

## **三、修正 Kilo 的模型配置（非常重要）**

我查了一下 Kilo 当前的官方文档，发现一个容易忽略的问题：

**Ollama 的 Context Length 和 Kilo 的 Context Limit 是两个独立配置。**

- Ollama 的 `num_ctx`：决定模型服务端接受多长的上下文。
- Kilo 的 `limit.context`：告诉 Kilo 模型的上下文容量是多少，用于 Token 统计和自动压缩。

两者不一致，就可能出现上下文管理异常。Run Local Models+1

建议先检查你的 `kilo.json` 或 `kilo.jsonc`。

如果你使用的模型 ID 是 `ollama/qwen4-35b:iq3-xxs-128k`，配置可以参考：

JSON

```
{
  "model": "ollama/qwen4-35b:iq3-xxs-128k",
  "provider": {
    "ollama": {
      "models": {
        "qwen4-35b:iq3-xxs-128k": {
          "name": "Qwen 35B IQ3-XXS",
          "tool_call": true,
          "limit": {
            "context": 131072,
            "output": 8192
          }
        }
      }
    }
  }
}
```

这里的 `context: 131072` 必须与 Ollama 实际配置一致，不能仅仅因为想要更大上下文就填写 256K。

另外，Kilo 官方明确指出，自定义模型如果没有声明 `limit.context`，可能无法正确启用自动上下文管理。Kilo

## **四、调整 Compaction 策略**

Kilo 的 Context 设置中有几个值得关注的选项：

- Auto-compaction：自动压缩。
- Compaction threshold：触发压缩的阈值。
- Context pruning：清理旧的工具调用结果。
- Compaction model：专门负责压缩上下文的模型。

官方文档：[Context Condensing](https://kilo.ai/docs/customize/context/context-condensing?utm_source=chatgpt.com)。

我建议：

| 配置 | 建议 |
| --- | --- |
| Auto-compaction | 开启 |
| Threshold | 70%～75% |
| Context pruning | 开启 |
| Compaction model | 尽量使用独立的小模型 |
| 主模型 | 保留 Qwen 35B |

为什么要单独设置 Compaction Model？

因为主模型负责理解代码和执行任务，压缩模型只负责整理历史信息。

不必每次都让 35B 模型承担这项工作。

如果你希望完全本地运行，可以考虑另行安装一个小型模型作为压缩模型，并确认 Kilo 的 Compaction Model 确实指向它，而不是默认回退到主模型。

先使用下面这份配置作为起点（合并到现有 `kilo.jsonc`，不要覆盖其他配置）：

JSON

```
{
  "compaction": {
    "auto": true,
    "threshold_percent": 70,
    "prune": true,
    "tail_turns": 2,
    "preserve_recent_tokens": 6000
  },
  "provider": {
    "ollama": {
      "models": {
        "qwen4-35b:iq3-xxs-128k": {
          "name": "Qwen 35B IQ3-XXS",
          "tool_call": true,
          "limit": {
            "context": 131072,
            "output": 8192
          }
        }
      }
    }
  }
}
```

这里有几个细节：

- 70% 提前触发压缩，避免到上下文极限才处理。
- `prune: true` 会清理较早的工具输出，官方默认并没有开启这项功能。
- 保留最近两轮对话，避免丢失当前操作细节。
- 6K tokens 限制最近对话的保留预算。

这些参数的具体作用见 [Kilo Context Condensing 配置文档](https://kilo.ai/docs/customize/context/context-condensing?utm_source=chatgpt.com)。

## **五、还有一个容易忽略的问题：MCP 工具太多**

Kilo 的上下文不仅包含聊天历史，还包含：

- System Prompt
- 工具定义
- MCP 工具 Schema
- 项目规则文件
- 文件读取结果
- 终端输出

即使 Compaction 已经清理了历史对话，这些固定内容仍然可能占据大量上下文。

所以建议：

1. 暂时关闭不使用的 MCP Servers。
2. 不要让 Agent 一次性读取整个 `node_modules`、`build`、`.git` 等目录。
3. 避免一次性输出大量源代码和终端日志。
4. 使用 Architect 模式分析项目，Code 模式执行具体修改。

Kilo 官方也特别建议本地模型减少 MCP 工具、保持会话简洁。Run Local Models+1

## **六、我建议你现在按这个顺序操作**

## **恢复与优化 checklist**

完成进度

# **0****/****8**

检查 git status 和 git diff，保护未提交修改创建新 Kilo Session确认 Kilo limit.context = 131072启用 Auto-compaction，设置 70% 阈值开启 Context Pruning关闭暂时不需要的 MCP Servers先让 Agent 生成项目架构索引，不要一次读取全部代码将分析进度保存到项目文件，定期更新

## **七、我还想进一步确认一个问题**

你目前使用 Kilo 的哪种模式？

Code Mode（自主读取、修改代码）Architect Mode（分析架构、制定方案）Debug ModeOrchestrator / 多 Agent 协作

**我的最终判断：** 对于你的 24GB M4 Pro，最值得投入的是建立项目级持久化知识库和分层 Agent 工作流，而不是继续挤压内存来追求更大的 Context。这样即使以后换成 200K、1M 上下文的云端模型，整个工作流也能继续使用。

## User

出错的session 并没有写任何文件， 新session 怎么读取上一次的分析结果

## Assistant

你说得对。**既然出错的 Session 没有生成任何分析文件，那么我前面建议新 Session 读取**`.kilo/project/`**下的分析文件，在当前情况下是行不通的。**

不过，有一个好消息：**Kilo 会保存本地 Session 的完整聊天历史，即使 Compaction 失败，也不代表之前的分析记录全部丢失。**

你不需要立即放弃上一次 Session，也不需要从头分析项目。

我建议先尝试从旧 Session 恢复分析结果。

## **1. 最简单的方法：把旧 Session 的历史引入新 Session**

Kilo 官方提供了 Past chats 功能。

在新 Session 的输入框中：

1. 输入 `@`。
2. 选择 `Past chats`。
3. 搜索之前出错的 Session。
4. 选择它，将历史聊天作为上下文加入新 Session。
5. 发送下面这段指令。

可以直接使用这段 Prompt：

Writing

请检索我之前的 Kilo Session，找到最近一次针对当前项目进行的项目结构分析。

请从历史对话中恢复以下信息：

1. 已经分析过的目录和模块。
2. 已经识别的核心类、函数和数据结构。
3. 已经梳理的模块依赖关系和调用关系。
4. 已经形成的架构理解和设计结论。
5. 尚未完成的分析工作。
6. 上一次因为 Context 超限而中断的位置。

重要要求：

- 不要重新从头分析项目。
- 不要假设上次已经分析过整个项目。
- 明确区分已经确认的结论和推测。
- 优先复用上次已经获得的分析结果。
- 恢复后，将分析结果整理成 Markdown 文件，持久化到项目的 .kilo/project/ 目录。

先向我汇报恢复到的分析结果，再继续工作。

## **2. 如果 Past chats 无法恢复：导出旧 Session**

这是我更推荐的可靠备份方式。

Kilo 官方支持导出完整 Session Transcript。

在旧 Session 中执行：

Plain text`/export`

选择 Markdown 文件保存位置。

也可以使用 CLI：

Bash

```
# 查看 Session
kilo session list

# 导出指定 Session
kilo export ses_xxxxx > old-session.json
```

官方文档：[Session History and Search](https://kilo.ai/docs/code-with-ai/agents/session-history?utm_source=chatgpt.com)、[Exporting local transcripts](https://kilo.ai/docs/code-with-ai/agents/chat-interface?utm_source=chatgpt.com)。

然后在新 Session 中让 Kilo 分析这个导出的历史文件。

注意：如果历史文件非常大，不要一次性把它全部塞进新 Session。可以先分段提取分析结论。

## **3. 还有一种方式：直接恢复旧 Session**

如果你使用的是 Kilo VS Code 插件：

- 打开 Kilo Sidebar。
- 点击 History。
- 选择 Local。
- 找到之前出错的 Session。
- 尝试重新打开。

Kilo 保留完整的 Session 历史记录，Compaction 失败不等于历史记录被删除。Kilo+1

## **我的建议**

按照优先级：

| 方法 | 推荐程度 |
| --- | --- |
| Past chats 引入旧 Session | 优先尝试 |
| Export 历史，再让新 Session 总结 | 最可靠 |
| 直接恢复旧 Session | 值得尝试 |
| 从头重新分析项目 | 最后选择 |

**还有一个关键提醒：** 不要把旧 Session 的全部历史直接复制进新 Session。因为它本身已经超过了 128K 限制，这样很可能再次触发 Compaction exhausted。

先恢复历史，再提取分析成果，最后保存成项目知识库。

这样才是真正解决这次问题的办法。

## User

Intel Nuc8 运行黑苹果，已知的成功案例中，支持的最高 MacOs 版本号是多少？

## Assistant

截至目前（2026 年 12 月），**Intel NUC 8 代已经有成功运行 macOS Tahoe 26 的黑苹果案例**，而且不只是能够启动，部分案例已经实现核显 Metal 图形加速、Wi-Fi、蓝牙、声卡等功能。

已验证案例：macOS Tahoe 26

## **1. 已找到的成功案例**

| NUC 型号 | CPU | 核显 | 成功运行的 macOS |
| --- | --- | --- | --- |
| NUC8i7BEH | i7-8559U | Iris Plus 655 | Tahoe 26.7.2 |
| NUC8i5BEHS | i5-8259U | Iris Plus 655 | Tahoe 26 |
| NUC8i5BEH | i5-8259U | Iris Plus 655 | Sequoia 15.5 |
| NUC8 冥王峡谷 | i7-8809G | Radeon RX Vega M | Tahoe 26 |

其中有两个特别值得关注的案例。

**案例一：NUC8i7BEH + Tahoe 26.7.2**

完整实机测试

- CPU：i7-8559U
- GPU：Iris Plus Graphics 655
- macOS：Tahoe 26.7.2
- OpenCore：1.0.8
- SMBIOS：iMac20,2
- Metal 3 图形加速正常
- Intel 有线网卡、Wi-Fi、蓝牙正常
- 声卡正常
- USB-C 扩展坞及显示输出经过测试

项目地址：[[NUC8intosh – GitHub](https://github.com/timliudev/NUC8intosh?utm_source=chatgpt.com)]

这是目前我找到的比较有参考价值的 NUC8 黑苹果项目，甚至提供了具体的 EFI 配置和硬件说明。

**案例二：NUC8i5BEHS + Tahoe 26**

[[老吴黑苹果 – NUC EFI 案例](https://hpglw.com/efi/desktop/intel/nuc/?utm_source=chatgpt.com)]

也有 NUC8i5BEHS 运行 Tahoe 26 的实机验证记录。

## **2. 我的建议**

如果你的 NUC8 是常见的 Bean Canyon 系列：

- NUC8i3BEH
- NUC8i5BEH
- NUC8i7BEH

那么我建议：

1. 可以直接以 macOS Tahoe 26 为目标。
2. 优先使用 OpenCore。
3. 参考 NUC8intosh 项目，而不是从零开始配置 EFI。
4. 特别注意 Intel 无线网卡在 Tahoe 下的驱动兼容性，不能简单认为所有功能都能直接工作。

## **3. 我想确认一下你的具体型号**

**你的 Intel NUC8 是哪个型号？**

NUC8i3BEHNUC8i5BEHNUC8i7BEHNUC8i5BEHSNUC8 冥王峡谷（Hades Canyon）其他型号

不同 NUC8 型号的核显、独显和无线网卡配置可能不同，确认型号后，我可以进一步判断 Tahoe 26 是否适合长期使用，以及哪些硬件可能存在兼容性问题。

## User

Nuc8 i5BEK

## Assistant

你的型号是 **Intel NUC8i5BEK（Bean Canyon）**，这是 NUC8 的短机身版本。

它采用：

- CPU：Intel Core i5-8259U（4 核 8 线程）
- 核显：Intel Iris Plus Graphics 655
- GPU：没有独立显卡
- 平台：Coffee Lake-U
- 内存：DDR4 SO-DIMM

这款机器的核显与 NUC8i5BEH 基本相同，因此可以参考 BEH 的黑苹果 EFI 配置，但不能直接假设 EFI 完全通用。

我查到了比之前更直接的证据：有专门针对 **NUC8i5BEK** 的 OpenCore 项目。

## **1. NUC8i5BEK 已知成功案例**

![全新第八代Intel 英特尔 NUC8i5BEK开箱_台式机_什么值得买](https://images.openai.com/static-rsc-4/SRz4PDTU93VqzxAPQVMAj5A89O9MztE2TAnCgY5Gd1PTRfDGDT3qkb90RyOZGaou_OnA9FCwIkvu51iwdeIKIqJIE3r3R7E74K4_XX-ZehjqaqrteZ3SqU2gU4YMSShbFdzceu3Prqyi0DM6Bsz6DaUM7HbznC9WajaRYhue6hU?purpose=inline)

[**NUC8i5BEK-Hackintosh**](https://github.com/Hyejeongdd/NUC8i5BEK-Hackintosh?utm_source=chatgpt.com)

专门针对你的型号制作的 EFI 和安装指南。

已有 Monterey 实机安装配置，使用 Iris Plus 655。

![Intel NUC8i5BEB Mainboard (Intel Core i5-8259U 4x 2.30GHz, 1x HDMI, 1x M.2)
               [  Intel NUC  
]](https://images.openai.com/static-rsc-4/dgiXo_1TME4FxKcrinIC247XylK1Zi3tX3Z_fsi9hI--ndG7r_HbNqGz9e-916ZE3BORX9P7ALUFFFG2tSPV08pGzo_BrxVl9GOz0gyZcvG7BpEXC02cAJ4AwPpxPEgDcccHNXxSFs7Obd9cGJzPuArIz2AhdU1U8IqH-Ap4Oao?purpose=inline)

[**NUC8 系列 OpenCore EFI**](https://github.com/dongyubin/nuc8i5beh?utm_source=chatgpt.com)

明确列出支持 NUC8i5BEK，覆盖多个 macOS 版本。

另外，[NUC8intosh](https://github.com/timliudev/NUC8intosh?utm_source=chatgpt.com) 已经有 NUC8i7BEH 运行 Tahoe 26.7.2 的实机记录。虽然不是你的 i5BEK，但两者使用相同的 Iris Plus 655 核显。

## **2. 最高版本究竟是多少？**

我的判断：

| macOS 版本 | NUC8i5BEK 兼容性判断 |
| --- | --- |
| Monterey 12 | 有专门实机案例 |
| Ventura 13 | 有 EFI 适配 |
| Sonoma 14 | 有 EFI 适配 |
| Sequoia 15 | 有同系列 EFI 适配 |
| Tahoe 26 | 有同系列硬件成功案例，但尚未找到 NUC8i5BEK 本机确证 |

**因此，目前可以确认的是：Sequoia 15 有较成熟的同系列 EFI 支持；Tahoe 26 值得尝试，但我不会把 BEH 的成功直接算作 BEK 的实机验证。**

## **3. 我建议你怎么选**

如果是我来配置：

- 想稳定使用：优先 macOS Sequoia 15。
- 想体验最新系统：尝试 Tahoe 26。
- EFI：从 NUC8 系列项目开始修改，不要直接照搬其他型号的 USB 映射。

还有一个重要问题：

**你的 NUC8i5BEK 是否更换过无线网卡？**

这会影响安装后的 Wi-Fi、蓝牙、隔空投送和接力功能。原装 Intel 9560 与更换的 Broadcom 苹果网卡，配置方案差别比较大。
