# kilo stop and continue with new session

## User

kilo中断了 Compaction exhausted: context still exceeds model limits after 3 attempts. Start a new session to continue.

该怎么处理？

## Assistant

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
- 恢复后，将分析结果整理成 Markdown 文件，持久化到项目的 ./docs/ 目录(若没有，请新建)。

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

