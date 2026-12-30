# 游戏开发小模型

**User:** @mebusy

## @mebusy

详细罗列一下游戏开发流程中，非常实用的专精小模型，不超过2B参数的那种。

## Copilot

我先在 Hugging Face 上核对候选模型的参数量和许可证，避免超过 2B 或记错。

终端无法访问 Hugging Face，改用网页抓取抽查几个较新的模型。

# 游戏开发实用小模型（≤2B 参数）

本机连不上 Hugging Face，以下**凭记忆整理，参数量为约数，许可证和新版本请到模型卡复核**。⚠️ 表示商用有限制或有坑。

## 1. 2D 美术
| 模型 | 参数 | 用途 |
|---|---|---|
| SD 1.5 + LoRA/ControlNet | ~1.1B（不含插件） | 图标、像素风、线稿上色；生态最全 ⚠️OpenRAIL 条款 |
| SD-Turbo | ~1.2B | 快速概念草图 ⚠️Stability 许可 |
| BiRefNet | ~0.2B | 抠图、切立绘 |
| SAM 2.1 | ≤0.22B | 点选分割、拆部件 |
| LaMa | ~50M | 去水印位、补背景 |
| Real-ESRGAN | ~17M | 老素材、贴图超分 |
| Depth Anything V2 Small | ~25M | 视差层、2.5D 效果 |
| RIFE | ~10M | 序列帧补帧（像素风易糊） |

## 2. 3D 与材质
| 模型 | 参数 | 用途 |
|---|---|---|
| TripoSR | ~0.5B | 单图生成白模、占位资产 |
| TripoSG | ~1.5B | 质量更好的单图生 3D |
| Hunyuan3D-2mini | DiT ~0.6B | 轻量生 3D ⚠️地区限制 |
| UniRig | <2B | 自动骨骼和蒙皮 |
| Marigold | ~1B | 从图片估深度、法线 |

## 3. 动画
- **MoMask**（几十 M）：文本生成动作。
- **HY-Motion Lite**（~0.46B）：文生动作 ⚠️另需大型文本编码器，整套超 2B。
- **Audio2Face-3D**（小模型）：语音驱动口型和表情。

## 4. 语音与音频
| 模型 | 参数 | 用途 |
|---|---|---|
| Kokoro | 82M | 极轻量 TTS，适合端侧 NPC |
| Qwen3-TTS | 0.6B / 1.7B | 中文配音、音色设计/克隆 |
| Chatterbox | ~0.5B | 带情绪控制的 TTS |
| SenseVoice Small | ~0.23B | 中文语音指令、情绪识别 |
| Whisper large-v3-turbo | ~0.8B | 多语字幕 |
| Silero VAD | <1M | 检测玩家是否在说话 |
| Stable Audio Open Small | ~0.34B（主干） | 音效、短氛围声 ⚠️社区许可 |
| MusicGen small/medium | 0.3B / 1.5B | 配乐原型 ⚠️权重非商用 |
| Demucs | ~40M | 分离人声和伴奏 |

## 5. 文本、NPC 与代码
| 模型 | 参数 | 用途 |
|---|---|---|
| Qwen3 0.6B | ~0.75B | 闲聊、意图分类、JSON 生成 |
| LFM2.5 1.2B | ~1.2B | 端侧 NPC 对话 |
| Gemma 3 1B | ~1B | 轻量对话 |
| FunctionGemma | 270M | 自然语言转游戏指令（建议微调） |
| Qwen2.5-Coder 1.5B | ~1.5B | 本地代码补全 |

## 6. 本地化、检索与风控
- **HY-MT1.5-1.8B**：游戏文本翻译，支持术语干预 ⚠️地区限制。
- **NLLB-200**（0.6B/1.3B）：多语言覆盖广 ⚠️非商用。
- **EmbeddingGemma / BGE-M3**（0.3B/0.57B）：NPC 记忆、剧情设定检索。
- **bge-reranker-v2-m3**（0.57B）：检索结果重排。
- **Qwen3Guard 0.6B**：聊天和生成内容审核。

## 7. QA 与工具链
- **Florence-2**（0.23B/0.77B）：截图描述、OCR、UI 元素定位。
- **SmolVLM2 500M**：素材自动打标。
- **PaddleOCR-VL**（~0.9B）：检查本地化界面文字。
- **Moondream2**（~1.9B）：截图问答，辅助发现穿模、缺贴图（需实测）。

## 最值得先接入的
1. **提效**：BiRefNet、SAM 2.1、Real-ESRGAN。
2. **中文配音与字幕**：Qwen3-TTS、SenseVoice。
3. **运行时 NPC**：Qwen3 0.6B、EmbeddingGemma、Qwen3Guard、Kokoro。

端侧部署可用 llama.cpp（LLM）、sherpa-onnx（语音）、ONNX Runtime 或 Unity Inference Engine（视觉等）。多个模型同时运行时，要按总内存和帧时间预算评估。
