# Stable Diffusion 与 ComfyUI 入门

## 先看结论

- **Stable Diffusion（SD）是图像生成模型家族；ComfyUI 是运行模型、组织工作流的工具。** ComfyUI 可以运行 SD，也可以运行 FLUX 等其他模型，或者只做图片处理。SD 不依赖 ComfyUI 才能运行。
- **Mac mini M4 Pro / 24 GB：先用 SDXL 1.0 Base。** 从 `1024×1024`、单张生成、约 `25` 步开始，不必一开始就安装 Refiner、自定义节点或放大模型。
- **介意出图速度：先在现有 Mac 试 SDXL Lightning。** 如果经常批量生成，或每天大量跑普通 SDXL，再考虑 NVIDIA 独显。主要优势来自 GPU 和 CUDA 生态，不是 Linux 本身。

## Stable Diffusion 怎么出图

以典型的 SDXL 文生图为例：

1. **编码提示词。** 文本编码器将正向和负向提示词转换成模型可用的条件。文字是引导，不是精确的布局指令。
2. **初始化噪声。** 根据随机种子 `seed` 在潜空间生成初始噪声。潜空间比像素空间小，主要生成计算在这里完成。
3. **迭代采样。** 模型根据当前潜变量、噪声阶段和文本条件给出预测，采样器据此反复更新潜变量。
4. **解码成图。** VAE 将最终潜变量转换为可见的 RGB 图片。在图生图中，VAE 通常还负责先把输入图片编码到潜空间。

提示词提供方向，种子提供起点，模型决定它擅长生成什么样的画面。需要严格保留动作、轮廓或布局时，优先使用结构控制，而不是不断加长提示词。

### 常见组件

| 组件 | 用途 |
| --- | --- |
| Checkpoint | 主要模型权重；有些文件还包含文本编码器和 VAE |
| LoRA | 不替换整个底模，调整特定风格、角色、服装或概念的表现 |
| VAE | 在像素图与潜变量之间转换 |
| ControlNet | 用姿势、边缘或深度等信息约束构图和结构 |
| 参考图适配器 | 用参考图的视觉特征引导生成，例如 IP-Adapter |

例如，把室内照片变成水彩插画时，水彩 LoRA 影响画法，深度或边缘 ControlNet 约束布局，图生图的 `denoise` 则决定原图允许被重绘多少。它们解决的是不同问题。

## ComfyUI 怎么组织工作流

ComfyUI 用节点处理数据，用连线传递模型、文本条件、潜变量、图片或遮罩。SD 可以视为工作流里可替换的生成引擎，但通常不是一个孤立节点：换成另一模型家族时，往往还要调整加载器、文本编码、采样节点或参数。

典型的 SDXL 文生图工作流：

```text
Checkpoint Loader ── MODEL ───────────────────→ KSampler
                  ├─ CLIP → 正向文本编码 ─────→ KSampler
                  ├─ CLIP → 负向文本编码 ─────→ KSampler
                  └─ VAE ────────────────────→ VAE Decode

Empty Latent Image ───────────────────────────→ KSampler
KSampler ── LATENT ──→ VAE Decode ── IMAGE ──→ Save Image
```

`Empty Latent Image` 用来指定尺寸和批量大小，不是给模型一张纯色参考图。做图生图时，通常改用 `Load Image → VAE Encode` 为采样器提供输入潜变量。

节点图的价值在于可以单独调试、替换或复用某一步。例如，同一张生成结果既可直接保存，也可走放大分支；或者固定种子，只换 LoRA 对比效果。工作流可保存为 JSON，ComfyUI 保存的 PNG 通常也能携带工作流元数据，未被剥离时可拖回界面还原节点图。

**工作流文件不是独立安装包。** 分享 JSON 或 PNG 不会打包模型权重、自定义节点和输入素材。自定义节点可以执行本地代码，应使用可信来源；模型权重优先选可信来源的 `.safetensors`。商用前分别核对底模、衍生模型和附加权重的许可证。

## 模型怎么选

| 模型 | 适合什么情况 | 起步建议 |
| --- | --- | --- |
| **SDXL 1.0 Base** | 日常出图、学习 ComfyUI、需要成熟的 LoRA 和工作流生态 | M4 Pro 24 GB 首选；从 `1024×1024` 单张开始 |
| **SDXL Lightning / Turbo** | 少步出图、快速试构图和提示词 | 按发布说明设置步数、CFG、采样器和调度器；Turbo 的典型分辨率是 `512×512` |
| **SD 1.5** | 资源开销更小，或已有依赖 SD 1.5 的 LoRA、插件和工作流 | 典型训练分辨率约 `512×512`；不必仅因为机器是 Mac 就降到这一系列 |
| **SD 3.5 Medium** | 想比较提示词遵循和画面表现 | 可作为第二套模型，使用专用模板；不建议把 SD 3.5 Large 当作起点 |

不要默认 checkpoint、LoRA 和 ControlNet 可以跨系列互换。SD 1.5 的 LoRA 通常不能直接用于 SDXL，SD 3.5 也不能只靠替换 SDXL 工作流里的 checkpoint 跑起来。

## 在 Mac 上安装和跑通

1. 安装并打开 [ComfyUI Desktop（macOS）](https://docs.comfy.org/installation/desktop/macos)，使用支持 Apple Silicon 的版本。原生安装通常通过 PyTorch 的 MPS 后端使用 GPU，不需要 CUDA。
2. 打开 **SDXL 文生图模板**。如果模板提示缺少模型并提供下载按钮，可以直接在界面里下载。
3. 如果没有下载按钮，到 [SDXL 1.0 Base 官方模型页](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)下载 `sd_xl_base_1.0.safetensors`（约 7 GB），放入 ComfyUI 实际使用的 `models/checkpoints/`，再刷新模型列表。
4. 在 `Load Checkpoint` 节点选中模型，填好提示词，设 `1024×1024`、`batch_size = 1`、约 `25` 步，点击 **Queue**。先确认最小工作流可用，再逐步加 LoRA、ControlNet 或放大。

SDXL Base 是加载到 ComfyUI 里的权重文件，不是另一个应用。Mac 的 24 GB 是 CPU 和 GPU 共享的统一内存，不是独立的 24 GB 显存。避免依赖 CUDA 的自定义节点；如果加多个模型后明显变慢，先在「活动监视器」检查内存压力，保持单张生成，并尝试把放大拆到下一次运行。

### 常用参数

| 参数 | 控制什么 | 实用建议 |
| --- | --- | --- |
| `seed` | 初始随机噪声 | 比较参数时固定种子；跨机器或后端不保证像素级一致 |
| `steps` | 采样迭代次数 | 不是越多越清晰；少步模型按自己的说明配置 |
| `CFG` | 在采用经典 classifier-free guidance 的流程里，控制文本引导强度 | 太低可能不够贴合提示词，太高可能导致画面生硬或过饱和 |
| `sampler` | 每一步用什么算法更新潜变量 | 入门先固定一个采样器 |
| `scheduler` | 各步如何分配噪声级别 | 与采样器是两个不同选项，按模型建议搭配 |
| `denoise` | 从已有潜变量出发时允许重绘多少 | 典型文生图用 `1.0`；图生图数值越低，通常保留越多原图结构 |
| `width` / `height` | 输出尺寸 | 优先用接近模型原生训练尺度的尺寸；更大的成图可后续放大 |

练习时一次只改一个变量。例如固定模型、提示词和种子，只把图生图的 `denoise` 从 `0.3` 调到 `0.6`，观察原图的形状、颜色和纹理保留了多少。

## 出图慢，要不要换 Linux + NVIDIA？

**如果经常跑 SDXL、批量生成或叠加多个控制节点，中高端 NVIDIA 独显通常更合适。** Windows + NVIDIA 同样能跑 ComfyUI；如果想搭远程服务机或长期跑自动化任务，再优先考虑 Linux。

| 使用方式 | 硬件建议 |
| --- | --- |
| 偶尔出图，主要觉得试构图慢 | 先留在 Mac，用 SDXL Lightning 出草稿，定稿再跑 SDXL Base |
| 日常跑 SDXL、偶尔加 LoRA 或 ControlNet | 可从 **16 GB 显存**看起，例如 RTX 5060 Ti 16GB；更看重吞吐量可比较 RTX 5070 Ti 16GB |
| 批量出图、多阶段放大或更重的模型 | 考虑 **24 GB 或以上显存**。二手 RTX 3090 24GB 是一种选择，但要考虑功耗、散热和卡况 |

**显存容量与生成速度是两回事。** 显存决定能否装下模型和工作流；装得下时，显存更多不代表采样更快。比较两台机器时，用同一模型、分辨率、采样器、调度器和步数，分开记录首次加载和模型加载后连续出图的耗时。后者更能反映反复调提示词的体验。

## 官方资料

- [ComfyUI 文档](https://docs.comfy.org/)
- [ComfyUI GitHub](https://github.com/Comfy-Org/ComfyUI)
- [SDXL 1.0 Base 模型卡](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)
- [SDXL Lightning 模型卡](https://huggingface.co/ByteDance/SDXL-Lightning)
- [SDXL Turbo 模型卡](https://huggingface.co/stabilityai/sdxl-turbo)
