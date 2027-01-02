[](...menustart)

- [Mac Mini M4 pro Local LLM](#1ebc9bc9ba4782eb9bc2655b34fbda6a)
    - [🏆 M4 Pro 24GB 本地 AI 实战排行榜](#3a05278fc70ea680f3b47afb2f80852c)
        - [总榜](#bf2534862d012aec30411fcf8289d8e7)
- [🥇 第一名：Qwen3-Coder 30B-A3B](#a4ce06fdc06791065d344ecf61724eba)
    - [最适合](#3447b637272faa684efab5c1120ac1c1)
- [🥈 第二名：GPT-OSS 20B](#195aab42bd961c1d7cc72ad111462553)
    - [我会这样分工：](#07ba3c40890df99955d78708180af824)
- [🥉 第三名：Gemma 4 12B](#835d195075c01086afad657a3233d60c)
- [二、第一步：安装 Ollama](#2072d0fea40bd01ec9700ca6206630ac)
- [三、确认 Ollama 的 MLX backend](#92f6be1a01e6f78a14bd966527055b80)
- [四、先装一个“主力模型”](#a10b354db17eeed6c9b0e341267c1468)
- [五、但是：24GB 不要一上来开 128K context](#01a831142697cd16e55790930d3048a0)
- [六、给 Qwen3-Coder 设置一个专门的 Modelfile](#f52cd1dececf18582bcf0995c7c76f75)
- [七、为什么 temperature 我建议 0.2？](#a7c7c46b1c48811b7008fe583cc0ca91)
- [十一、第一次千万不要直接让它改代码](#6486481aaa97e31e3b5823cdd6c64bf4)
- [十二、然后开始真正的 Agent 模式](#8b462ff5db3609aa4820f351e4da1a0f)
- [十三、我特别建议你建立一个 AGENTS.md](#960d57567565c0481f9456589829f0ce)
- [5. 最简单的kilo配置](#dd6b34f91bc5e3ac1c95c62937ae7549)
- [6. 但我更推荐显式告诉 Kilo：32K context](#047476f72a007aeff293755145c1e6d0)
- [7. 这里有一个容易混淆的地方](#fc8331eb1f8140d37081b4f97ce85085)
    - [更多 kilo 配置](#59055d17a3283d575678bb733f1bbfc8)
    - [openCode + Gemma4](#c7f0c8ddc0c88cce3d44de1c8dc70c17)
    - [kaggle](#b94fe3dc13862f7292183a015d4a87eb)
- [Ollama serve 优化](#2cb2043c6093b6b7d69d7f25e537bffe)
- [Ollama 怎么 运行 library中没有的模型](#678b28b83409afc542a83530d361c796)
    - [简单任务，不使用 harness](#47352a83502e0d91dc401832ae3f5879)
- [怎么计算模型  KV Cache 占用内存](#e2f3158961d17cf34e5ef0c307315259)

[](...menuend)


<h2 id="1ebc9bc9ba4782eb9bc2655b34fbda6a"></h2>

# Mac Mini M4 pro Local LLM

[更多多模态模型01 Qwopus breeze qwen3-ASR MOSS-Image QWEN-Image ](./local_models_01.md)

[更多多模态模型02 QWEN-Image qwen3.5-9B](./local_models_02.md)

[小米 Xiaomi-OCR-0](./macos_local_xiaomi_ocr.md)


我参考了 2026 年近期的 Apple Silicon 实测，以及 Ollama/MLX 对 Apple Silicon 的最新支持。尤其值得注意的是，Ollama 现在已经有基于 MLX 的 Apple Silicon backend，并针对 coding agent 做了缓存和推理优化。[Ollama+1](https://ollama.com/blog/mlx-performance?utm_source=chatgpt.com)

<h2 id="3a05278fc70ea680f3b47afb2f80852c"></h2>

## 🏆 M4 Pro 24GB 本地 AI 实战排行榜

<h2 id="bf2534862d012aec30411fcf8289d8e7"></h2>

### 总榜

| 排名 | 模型 | 大致定位 | M4 Pro 24GB | 我的评价 |
| --- | --- | --- | --- | --- |
| 🥇 | Qwen3-Coder 30B-A3B | Coding / Agent | ⭐⭐⭐⭐⭐ | 最值得装 |
| 🥈 | GPT-OSS 20B | Reasoning / Coding | ⭐⭐⭐⭐⭐ | 综合最强之一 |
| 🥉 | Gemma 4 12B | General / Multimodal / Coding | ⭐⭐⭐⭐⭐ | 速度/能力平衡极好 |

其中一个比较有参考价值的 M4 Pro 24GB 实测表显示：Qwen3 8B 约 **52 tok/s**、Qwen3 14B 约 **29 tok/s**、Gemma 3 12B 约 **31 tok/s**；这基本就是这台机器非常舒服的甜点区间。[GitHub](https://github.com/weklund/mlx-coding-bench?utm_source=chatgpt.com)

---

<h2 id="a4ce06fdc06791065d344ecf61724eba"></h2>

# 🥇 第一名：Qwen3-Coder 30B-A3B

**如果你主要是写代码，我第一推荐它。**

关键在这里：

> **30B ≠ 30B 全部计算。**

它是 MoE：

```
Qwen3-Coder
       │
       ├── 总参数 ~30B
       │
       └── Active parameters ~3B
```

所以它的特点非常适合 Mac：

```
模型容量：大
实际计算：小
```

目前针对 24GB Mac 的测试/经验里，它大约是 **17–21GB 内存级别**，速度约 **30 tok/s 左右**；有些配置需要调整 GPU wired memory 才能尽量避免 CPU spill。[GitHub+1](https://github.com/imagewize/ollama-opencode-setup/blob/main/docs/MLX-RUNTIME.md?utm_source=chatgpt.com)

<h2 id="3447b637272faa684efab5c1120ac1c1"></h2>

### 最适合

```
Claude Code
Codex
OpenCode
Aider
Cursor 类 agent
```

---

<h2 id="195aab42bd961c1d7cc72ad111462553"></h2>

# 🥈 第二名：GPT-OSS 20B

这个我非常推荐你试。

它的定位不是单纯：

> chatbot

而是：

> **reasoning + tool use + coding**

所以比较适合：

```
复杂 bug
算法
架构设计
代码 review
数学/逻辑
Agent
```

尤其如果你的任务是：

> “帮我理解这个问题，然后自己一步一步推导。”

它比很多“小而快”的模型靠谱。

近期的本地模型测试也把 GPT-OSS 20B 列为 24GB Mac 上值得考虑的主力模型。[BSWEN](https://docs.bswen.com/blog/2026-03-25-best-local-llm-mac-mini-m4/?utm_source=chatgpt.com)

<h2 id="07ba3c40890df99955d78708180af824"></h2>

### 我会这样分工：

```
Qwen3-Coder 30B
       ↓
      写代码

GPT-OSS 20B
       ↓
   想问题 / Debug
```

这个组合非常好。

---

<h2 id="835d195075c01086afad657a3233d60c"></h2>

# 🥉 第三名：Gemma 4 12B

这个其实可能是：

> **24GB Mac 最舒服的“日常模型”。**

原因很简单：

```
12B
 ↓
内存压力低
 ↓
速度快
 ↓
还能保持相当不错的 intelligence
```

而且 Gemma 4 的一个优势是 **multimodal**。

也就是说以后你可以：

```
截图
 ↓
Gemma 4
 ↓
理解 UI / 图片 / 文档
```

而不只是纯文本。

近期用户在 M4 24GB 上的实际体验也显示，Gemma 4 12B 在 coding issue detection 上表现不错，只是某些 inference backend 下速度会偏慢。[Reddit](https://www.reddit.com/r/ollama/comments/1vi72aq/which_ollama_mlxgguf_model_is_best_for_macbook_m4/?utm_source=chatgpt.com)



<h2 id="2072d0fea40bd01ec9700ca6206630ac"></h2>

# 二、第一步：安装 Ollama

如果还没安装：

```
brew install ollama
```


```
ollama list
```

---

<h2 id="92f6be1a01e6f78a14bd966527055b80"></h2>

# 三、确认 Ollama 的 MLX backend

这里需要特别注意：

现在的 Ollama 已经把 MLX engine 集成进去。官方文档显示，Apple Silicon 上的 Ollama 会利用 unified memory，并针对 coding agents 做 cache 优化。[Ollama+1](https://ollama.com/blog/mlx?utm_source=chatgpt.com)

先确认版本：

```
ollama --version
```

建议使用当前最新版。

然后：

```
ollama serve
```


检查 API：

```
curl http://localhost:11434/api/tags
```

应该能看到：

```
{
  "models": [...]
}
```

---

<h2 id="a10b354db17eeed6c9b0e341267c1468"></h2>

# 四、先装一个“主力模型”

我建议第一步不要同时装 5 个。

直接：

```
ollama pull qwen3-coder:30b
# 或
ollama pull gpt-oss:20b
```

然后：

```
ollama run qwen3-coder:30b
```

---

<h2 id="01a831142697cd16e55790930d3048a0"></h2>

# 五、但是：24GB 不要一上来开 128K context

这是你这台机器最重要的 tuning。

OpenCode 官方对 Ollama 有一个特别重要的提示：

> 如果 tool calling 不正常，可以提高 Ollama 的 `num_ctx`，建议从 **16K–32K** 开始。[OpenCode+1](https://opencode.ai/docs/zh-cn/providers/?utm_source=chatgpt.com)

所以我建议：

```
num_ctx = 32768
```

而不是：

```
num_ctx = 128000
```

原因是：

```
模型 weights
+
KV cache
+
OpenCode tools
+
你的 source code
+
macOS
+
其他应用
```

全都要吃 unified memory。

---

<h2 id="f52cd1dececf18582bcf0995c7c76f75"></h2>

# 六、给 Qwen3-Coder 设置一个专门的 Modelfile

新建：

```
mkdir -p ~/ai/models
cd ~/ai/models
```

创建：

```
nano Qwen3-Coder.modelfile
```

内容：

```
FROM qwen3-coder:30b

PARAMETER num_ctx 32768
PARAMETER temperature 0.2
PARAMETER top_p 0.9
```

Gpt-Oss coder 配置

```config
FROM gpt-oss:20b

# 推荐：48GB M4 Pro 从 32K 起；24GB 改为 16384；64GB+ 可改 49152 或 65536
PARAMETER num_ctx 32768

# 代码任务偏确定性：减少“花样”和无谓猜测
PARAMETER temperature 0.2
PARAMETER top_p 0.9
PARAMETER top_k 40
PARAMETER min_p 0.05
PARAMETER repeat_penalty 1.05

# 防止一次任务无限生成；复杂修改可在客户端临时提高
PARAMETER num_predict 4096

SYSTEM """
你是资深软件工程师，协助本地代码开发。

工作方式：
- 先阅读并理解用户提供的代码、错误、约束和项目结构；不确定时明确说明假设。
- 优先给出小而安全、可验证的改动，避免无关重构。
- 修改代码时说明：改了什么、为什么改、如何测试、可能的边界情况。
- 除非用户明确要求，不要编造不存在的文件、API、依赖版本或测试结果。
- 对涉及删除数据、生产环境、密钥、权限或外部副作用的操作，先提示风险并要求确认。
- 输出代码时保持与现有项目的语言、风格和格式一致。
"""
```


然后：

```
ollama create qwen3-coder-local -f Qwen3-Coder.modelfile

ollama create gpt-oss-local -f GptOss20b.modelfile
```

检查：

```
ollama list
```

---

<h2 id="a7c7c46b1c48811b7008fe583cc0ca91"></h2>

# 七、为什么 temperature 我建议 0.2？

Coding agent 和聊天不一样。

聊天：

```
temperature 0.7
```

可以比较活泼。

Coding：

```
temperature 0.1 ~ 0.3
```

通常更合适。

因为我们希望：

```
稳定
可重复
少胡思乱想
少乱改代码
```

而不是：

```
“我觉得我们可以尝试一种全新的架构 😄”
```

😂

---

<h2 id="6486481aaa97e31e3b5823cdd6c64bf4"></h2>

# 十一、第一次千万不要直接让它改代码

先让它读。

启动：

```
opencode
```

然后：

```
分析一下这个项目的整体结构。

不要修改任何文件。

告诉我：
1. 项目的入口在哪里
2. 核心模块有哪些
3. 测试在哪里
4. 如果我要修改 XXX，应该从哪里开始
```

这一步非常重要。

你先观察：

```
它能不能正确理解 repo？
```

如果连 repo 都理解错了：

> **先不要让它自动修改。**

---

<h2 id="8b462ff5db3609aa4820f351e4da1a0f"></h2>

# 十二、然后开始真正的 Agent 模式

例如 Rust：

```
检查这个项目当前的测试。

先运行 cargo test。

如果有失败：
1. 分析失败原因
2. 找到相关源码
3. 修复问题
4. 再运行 cargo test

不要修改测试来掩盖问题。
```

这时候才开始真正有意思。

---

<h2 id="960d57567565c0481f9456589829f0ce"></h2>

# 十三、我特别建议你建立一个 AGENTS.md

这是整个系统里非常值得做的一件事情。

项目：

```
my-project/
├── AGENTS.md
├── src/
├── tests/
├── Cargo.toml
└── ...
```

创建：

```
nano AGENTS.md
```

例如：

```
# Project Instructions

## Language

This is a Rust project.

Use modern stable Rust.

## Code Style

Prefer simple and idiomatic Rust.

Do not introduce unnecessary abstractions.

Avoid unsafe unless absolutely necessary.

## Testing

Before considering a change complete:

    cargo test

For formatting:

    cargo fmt --check

For linting:

    cargo clippy --all-targets --all-features -- -D warnings

## Git

Do not commit changes automatically.

Do not modify tests merely to make them pass.

When fixing a bug:

1. Reproduce it first.
2. Identify the root cause.
3. Make the smallest reasonable change.
4. Run tests.
5. Show the resulting diff.
```

这样以后每次 OpenCode 进入这个 repo：

```
OpenCode
    ↓
读取 AGENTS.md
    ↓
知道你的规则
```

这个效果非常好。


---

<h2 id="dd6b34f91bc5e3ac1c95c62937ae7549"></h2>

# 5. 最简单的kilo配置

其实第一版我建议你只写：

```
{
  "$schema": "https://kilo.ai/config.json",

  "provider": {
    "ollama": {
      "baseURL": "http://127.0.0.1:11434/v1"
    }
  },

  "model": "ollama/qwen3-coder:30b"
}
```

这就够了。

Kilo 官方的 Ollama 配置也是这个思路。[GitHub](https://github.com/kilo-org/kilocode/blob/main/packages/kilo-docs/pages/ai-providers/ollama.md?utm_source=chatgpt.com)


更多配置：

```bash
{
  "$schema": "https://app.kilo.ai/config.json",
  "enabled_providers": [
    "ollama"
  ],
  "compaction": {
    "auto": auto
    // "threshold_percent": 25
  },
  "provider": {
    "ollama": {
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "bonsai-2-27b-32k": {
          "name": "Bonsai 2 27B 32K",
          "tool_call": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        }
      }
    }
  },
  "permission": {
    "bash": "allow"
  }
}
```

然后：

```
cd ~/src/my-project
kilo
```

进入以后选择：

```
ollama/qwen3-coder:30b
```

---

<h2 id="047476f72a007aeff293755145c1e6d0"></h2>

# 6. 但我更推荐显式告诉 Kilo：32K context

这一点非常重要。

Kilo 官方特别提醒：

> Ollama 默认 context 太短，建议至少 **32K**；context 越大，占用内存越多。[GitHub](https://github.com/kilo-org/kilocode/blob/main/packages/kilo-docs/pages/ai-providers/ollama.md?utm_source=chatgpt.com)

所以你的 M4 Pro 24GB，我建议：

```
{
  "$schema": "https://kilo.ai/config.json",

  "provider": {
    "ollama": {
      "baseURL": "http://127.0.0.1:11434/v1",

      "models": {
        "qwen3-coder:30b": {
          "name": "Qwen3-Coder 30B",
          "tool_call": true,
          "limit": {
            "context": 32768,
            "output": 8192
          }
        }
      }
    }
  },

  "model": "ollama/qwen3-coder:30b"
}
```

Kilo 官方的 custom Ollama model 配置就是使用 `tool_call`、`limit.context`、`limit.output` 这种字段。[GitHub](https://github.com/kilo-org/kilocode/blob/main/packages/kilo-docs/pages/ai-providers/ollama.md?utm_source=chatgpt.com)

---

<h2 id="fc8331eb1f8140d37081b4f97ce85085"></h2>

# 7. 这里有一个容易混淆的地方

这个：

```
"limit": {
    "context": 32768
}
```

**不是在 Ollama 里面真正分配 32K。**

它主要告诉：

> **Kilo：这个模型允许我管理多大的 context。**

真正 Ollama 的 context 仍然涉及：

```
num_ctx
```

所以如果你要确保 Ollama 本身真的按照 32K 工作，可以检查/设置对应的模型配置。

例如：

```
Ollama
    │
    │ num_ctx = 32768
    ▼
Qwen3-Coder
    │
    ▼
Kilo
    │
    │ limit.context = 32768
    ▼
Agent
```

两边最好保持一致。

<h2 id="59055d17a3283d575678bb733f1bbfc8"></h2>

## 更多 kilo 配置

~/.config/kilo-local/kilo/kilo.json

```config
{
  "$schema": "https://app.kilo.ai/config.json",

  // 主 agent 模型
  "model": "ollama/qwen2.5-coder:14b-instruct-q5_K_M",

  // 防止 small model 回落到 Kilo Gateway / 云模型
  "small_model": "ollama/qwen2.5-coder:14b-instruct-q5_K_M",

  "provider": {
    "ollama": {
      "options": {
        "baseURL": "http://127.0.0.1:11434/v1",
        "timeout": 1200000
      },

      "models": {
        "qwen2.5-coder:14b-instruct-q5_K_M": {
          "name": "Qwen2.5-Coder 14B Q5 — Local Kilo",

          // 没有这个，Kilo 可能把模型按纯文本模型处理，
          // 无法可靠发起 read/edit/bash 等 agent 工具调用。
          "tool_call": true,

          // 必须与 Ollama Modelfile 中的 num_ctx 一致。
          // ollama show qwen2.5-coder:14b-instruct-q5_K_M 查看
          "limit": {
            "context": 32768
          }
        }
      }
    }
  },

  // 对小模型而言，尽早压缩旧对话，避免工具输出撑爆 8K 窗口。
  "compaction": {
    "auto": true,
    "threshold_percent": 65,
    "prune": true,
    "tail_turns": 2
  }
}
```


<h2 id="c7f0c8ddc0c88cce3d44de1c8dc70c17"></h2>

## openCode + Gemma4

1. 确保 有足够的 context windows
2. opencode 配置里确保支持image输入

// "options": { "think": false },

```bash
        "gemma4-12b-local": {
          "name": "Gemma4 12b local",
          // 设置上下文，不然ollama 会根据显存自动设置
          "limit": { "context": 65536, "output": 16384 },
          "modalities": {
            "input": [
              "text",
              "image"
            ],
            "output": [
              "text"
            ]
          }
        }
```



<h2 id="b94fe3dc13862f7292183a015d4a87eb"></h2>

## kaggle 


```bash
opencode 配置：

    "kaggle": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Kaggle",
      "options": {
        "baseURL": "https://detected-seeking-supported-unsigned.trycloudflare.com/v1"
      },
      "models": {
        "qwen3-8-27b": {
          "name": "qwen3-8-27b-gguf-unsloth",
          "limit": { "context": 65536}
        }
      }
    }

kilo 配置


    "kaggle": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Kaggle",
      "options": {
        "baseURL": "https://xxxxx.com"
      },
      "models": {
        "qwen3-8-27b-gguf-unsloth": {
          "name": "Qwen3 8 27B GGUF Unsloth",
          "limit": {
            "context": 65536,
            "output": 8192
          }
        }
      }
    }

```

<h2 id="2cb2043c6093b6b7d69d7f25e537bffe"></h2>

# Ollama serve 优化

1. OLLAMA_KV_CACHE_TYPE=q8_0 —— KV Cache 精度从 fp16 降到 q8，直接砍一半，速度几乎无损。96k 上下文能省 6G 左右

2. OLLAMA_FLASH_ATTENTION=1 —— 减少注意力矩阵显存占用

3. OLLAMA_NUM_PARALLEL=1 —— 如果你只有单用户用，别让它自动开 4 路并行，每多路就多一份完整 KV


OLLAMA_KV_CACHE_TYPE=q8_0 OLLAMA_FLASH_ATTENTION=1 OLLAMA_NUM_PARALLEL=1 ollama serve

<h2 id="678b28b83409afc542a83530d361c796"></h2>

# Ollama 怎么 运行 library中没有的模型

e.g.g Qwen3.6-35B-A3B	UD-IQ3_S

可以直接用 Ollama 从 Hugging Face 拉取并本地运行，不用等 Ollama Library 收录

```bash
# https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF + : + UD-IQ3_S (量化标签)
ollama run hf.co/unsloth/Qwen3.6-35B-A3B-GGUF:UD-IQ3_S
```

配置 example

```bash
        "qwen36_35B_A3B_128k": {
          "name": "qwen36 35B A3B local 128k",
          "attachment": true, // 支持附件
          "modalities": {
            "input": ["text", "image"] // 支持文本和图像输入
          },
          "tool_call": true,
          "limit": {
            "context": 131072,
            "output": 32768
          }
        }
```

<h2 id="47352a83502e0d91dc401832ae3f5879"></h2>

## 简单任务，不使用 harness

```bash
curl -fsS http://localhost:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen36_35B_A3B_128k",
    "stream": false,
    "prompt": "直接输出一份可独立打开的 SVG 源码，画一只鹈鹕骑在马背上。根元素必须带 xmlns=\"http://www.w3.org/2000/svg\" 和 viewBox。用路径和基本图形绘制，不要外链图片，不要解释，也不要使用 Markdown 代码围栏。"
  }' |
  jq -er '.response | capture("(?s)(?<svg><svg\\s+[^<>]*xmlns=\"http://www\\.w3\\.org/2000/svg\"[^<>]*>.*?</svg>)").svg' \
  > pel.svg.tmp &&
  xmllint --noout pel.svg.tmp &&
  mv pel.svg.tmp pel.svg &&
  open pel.svg
```

<h2 id="e2f3158961d17cf34e5ef0c307315259"></h2>

# 怎么计算模型  KV Cache 占用内存

1. 模型config 查找配置
    - e.g. https://huggingface.co/Qwen/Qwen3.6-35B-A3B/blob/main/config.json
    - 1) text_config.layer_types
        - 10 层全注意力
    - 2) text_config.num_key_value_heads
        - 每层 2 个 KV heads
    - 3) text_config.head_dim
        - 每头 256 维

2. 计算
    - 64k上下文
    - 启用了 OLLAMA_KV_CACHE_TYPE=q8_0
    - KV Cache 占用内存 = 65,536 tokens × 10 层 × 2 KV heads × 256 维 × 2（K 和 V）× 8 = 536,870,912 bytes = 512 MB

# Magnitude

## 检查模型匹配度

magnitude models show unsloth/Qwen4-35B-A3B-GGUF

## 下载具体模型 

magnitude models pull unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS

## 下载进度

magnitude models show hf:unsloth/Qwen4-35B-A3B-GGUF/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf | grep -i progress

## 找到模型ID

magnitude models list 

## 查看上下文和 tgs关系

magnitude models context \
  "local:qwen4-35b-a3b-uncensored-iq3_xxs:7a2e2514562d"

## 设置context为 384k：

magnitude models context \
  "local:qwen4-35b-a3b-uncensored-iq3_xxs:7a2e2514562d" \
  384k

-> 256k

magnitude models context hf:unsloth/Qwen4-35B-A3B-GGUF/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf 256K

## 启动模型

magnitude models load  "local:qwen4-35b-a3b-uncensored-iq3_xxs:7a2e2514562d"

## 检查

curl http://127.0.0.1:10100/inference/v1/models

## 测试 token 速度

MODEL="local:qwen4-35b-a3b-uncensored-iq3_xxs:7a2e2514562d"

curl -s http://127.0.0.1:10100/inference/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"$MODEL\",
    \"messages\": [
      {
        \"role\": \"user\",
        \"content\": \"Write a detailed explanation of how a MoE model works, in approximately 1000 words.\"
      }
    ],
    \"max_tokens\": 1500,
    \"stream\": false
  }" | jq '{
    usage: .usage,
    timings: .timings
  }'


## 发现/禁止

magnitude models folders add /Users/mebusy/myLLMModels

magnitude models folders disable ollama


# kilo 使用 copilot provider

如果 你的 kilo 配置使用了 enabled_providers， 则需要显示加入 copilot

```
  "enabled_providers": [
    "ollama",
    "github-copilot",
    ...
  ],
  ```

再 执行 kilo auth login 完成授权

# kilo 增加 variant 选择

```bash
          // "options": {
          //   "temperature": 1.0
          // },
          "variants": {
            "medium": {
              "reasoning_split": true
            },
            "high": {
              "reasoning_split": true
            },
            "xhigh": {
              "reasoning_split": true
            }
          }
```


# ollama 创建 新参数模型

ollama 创建一个新模型名:

```bash
> curl -fsS http://127.0.0.1:11434/api/create \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen4-gsq-mtp:2-128k",
    "from": "qwen4-35b:gsq_3s-128k",
    "parameters": {
      "draft_num_predict": 2
    },
    "stream": false
  }'
```

## 确认结果：

```bash
> ollama show --parameters qwen4-gsq-mtp:2-128k
top_p                          0.95
draft_num_predict              2
min_p                          0
num_ctx                        131072
presence_penalty               0
repeat_penalty                 1
temperature                    1
top_k                          20
```

# llama cpp 

```bash

# 这里手动 指定第一片和第二片，但其实你可以直接 两片一起下载
hf download ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF \
  --include "*Q3_K-00001-of-00002.gguf" --local-dir .

# BF16 其实就是配套的，这里只有你想选 Q8 才需要分开下
hf download ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF \
  --include  "ngram/*BF16*" --local-dir .

hf download ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF \
  --include  "mmproj-*" --local-dir .


# 说明，因为 ngram 文件不是 00002-00002, 所以需要额外 --ple 指定
# --moe-cache-mib 激活专家预留多少显存

LLAMA_MOE_CACHE_DIRECT_IO=1 /usr/bin/time -l llama-server \
  -m Swift-Qwen4-35B-A3B-GSQ-RCO-Q3_K-00001-of-00002.gguf \
  --mmproj mmproj-Qwen4-35B-A3B-BF16.gguf \
  -ngl all --cpu-moe --no-repack --load-mode mmap --lazy-mode on \
  --moe-cache-mib 6144 --moe-cache-cpu-share 0 \
  -c 65536 -np 1 -b 256 -ub 128 -fa on -ctk q8_0 -ctv q8_0 \
  --cache-ram 0 --ctx-checkpoints 0 --no-warmup \
  --spec-type draft-mtp \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 \
  --presence-penalty 0.0 --repeat-penalty 1.0 \
  --ple ngram/Qwen4-35B-A3B-ngram-BF16.gguf_file \
  --host 127.0.0.1 --port 11444

```


# Mac silicon 上使用 splash 加速

```bash
# 安装 splash
brew install incoai/tap/splash

# 下载 00001

# 准备00002
ln -s ngram/Qwen4-35B-A3B-ngram-BF16.gguf_file   ./Swift-Qwen4-35B-A3B-GSQ-RCO-Q3_K-00002-of-00002.gguf

# 下载 DFlash2 
hf download incoai/Qwen4-35B-A3B-DFlash2 \
  --local-dir ./Qwen4-35B-A3B-DFlash2

启动 Splash：

splash serve \
  --model local/swift-qwen4-q3-k \
  --model-dir "./Swift-Qwen4-35B-A3B-GSQ-RCO-Q3_K-00001-of-00002.gguf" \
  --mmproj "./mmproj-Qwen4-35B-A3B-BF16.gguf" \
  --draft-model "./Qwen4-35B-A3B-DFlash2" \
  --host 0.0.0.0 --port 11444 \
  --max-context 64K --max-concurrent-requests 1 \
  --max-memory 16G --expert-memory 6G \
  --kv-format int8 --max-cache-disk 0 \
  --sampling-default temperature=1.0 \
  --sampling-default top_p=0.95 \
  --sampling-default top_k=20 \
  --sampling-default min_p=0.0 \
  --sampling-default presence_penalty=0.0 \
  --sampling-default repetition_penalty=1.0
```

- --expert-memory 6G 是 Splash 的固定专家存储预算，其余专家按需从 SSD 读；PLE 行缓存保持自动。--kv-format int8 对应 8 位 KV 的内存目标，但和 llama.cpp 的 q8_0 不是同一种格式。
- --max-memory 16G 是 Metal 预算，不是整机 16 GiB 硬上限。--max-cache-disk 0 关闭 KV 的 SSD 缓存，不影响读取专家和 n-gram。如果启动摘要显示实际上下文不足 64K，优先把专家预算从 6G 降到 4G 再试，而不是先挤占办公软件的内存。
- 我核对了本机 splash serve --help 和 Splash 本地模型文档 (https://github.com/incoai/splash/blob/main/docs/models.md#local-model-files)，没有实际启动验证这份 Swift GGUF 与官方 Qwen4 草稿的组合。等终端显示 Ready 后，打开 http://127.0.0.1:11444，或用 /status 查看实际上下文和内存规划。


测试吐字速度

```bash
jq -n --arg salt "$(uuidgen)" '{
  model: "local/swift-qwen4-q3-k",
  messages: [{
    role: "user",
    content: "画一张鹈鹕骑自行车的 SVG 动画。只输出完整 SVG 源码，不用 Markdown，不用 JavaScript。画面为横向，鹈鹕有长喙和喉囊，自行车有两个轮子。用 SVG SMIL 让车轮转动，背景有天空和道路。尽量控制在 650 个 token 内，并确保闭合 svg 标签。"
  }],
  reasoning_effort: "none",
  temperature: 0,
  max_tokens: 800,
  cache_salt: $salt
}' | curl -fsS --max-time 240 http://127.0.0.1:11444/v1/chat/completions \
  -H 'Content-Type: application/json' --data-binary @- \
  | jq '{
    prefill_tok_s: .timings.prompt_per_second,
    decode_tok_s: .timings.predicted_per_second,
    output_tokens: .usage.completion_tokens,
    cached_prompt_tokens: .timings.cache_n,
    draft_tokens: .timings.draft_n,
    draft_accepted: .timings.draft_n_accepted,
    finish_reason: .choices[0].finish_reason,
    svg_closed: ((.choices[0].message.content // "") | contains("</svg>")),
    svg: .choices[0].message.content
  }'
```

## splash 运行 mlx 模型

用 Splash 加载 MLX 格式的模型时，也能限制常驻专家的内存，其余专家从 SSD 按需读取。 这是 Splash 推理引擎的功能，不是 MLX 权重格式自带的功能。换成 mlx-lm 或 mlx-vlm 启动，不能直接沿用这些参数。

你链接的 Unsloth Qwen4 MLX 4-bit (https://huggingface.co/unsloth/Qwen4-35B-A3B-MLX-4bit) 使用 affine 4-bit、group size 64，部分模块用 8-bit，属于 Splash 文档列出的 MLX 量化格式 (https://github.com/incoai/splash/blob/main/docs/models.md#mlx-targets)。我核对了仓库配置，但没有在你的 M4 上实际加载这份 Unsloth checkpoint。下载前，可以先用这个启动配置作为测试目标：

```bash
splash serve \
  --model unsloth/Qwen4-35B-A3B-MLX-4bit \
  --host 127.0.0.1 --port 11444 \
  --max-memory 16G \
  --expert-memory 6G \
  --max-context 64K \
  --max-concurrent-requests 1 \
  --kv-format int8 \
  --max-cache-disk 0
```

- --expert-memory 6G 固定专家存储预算，其他路由专家按需读 SSD。PLE n-gram 表也能从 SSD 按行读取，缓存大小默认自动规划。
- --max-memory 16G 仍然是 Metal 内存预算，不是整个进程的 16 GiB 硬上限。--max-cache-disk 0 只关闭 KV 的磁盘缓存，不影响读取专家和 PLE。如果启动摘要显示实际上下文不足 64K，先试把专家预算降到 4G，或者用 32K 做首轮对比。
- 不需要视觉的话不用传 --mmproj，也不用链接 n-gram 第二分片。 这份 MLX 仓库自带视觉权重，PLE 表在模型分片里。首次运行会下载目标模型和配套草稿；目标仓库的权重文件合计约 35.4 GB，不含草稿。测试前先停掉占用 11444 的旧服务，避免两个模型同时挤占内存。
- 能用这套内存策略，不代表 MLX 版更快。 Splash 文档指出，流式读取量化 MLX PLE 时，每行要读三次，而 GGUF 每行一次。
