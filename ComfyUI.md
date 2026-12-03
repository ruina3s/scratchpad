# ComfyUI

自定义插件等插件安装管理：**ComfyUI-Manager**



安装自定义节点需安装依赖时可替换为国内镜像站：

```cmd
"E:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\.venv\Scripts\python.exe" -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

针对你 **RTX 3060 12GB** 的配置，要同时满足图片和视频生成，需要分别准备两套“主模型”，但它们可以**共用**文本编码器和 VAE 文件，这样能省下不少下载空间。

下面是为你整理的完整文件清单。

### 📋 图片+视频 完整安装清单（12GB VRAM 适配）

| 组件类型               | 推荐文件                                                    | Hugging Face 链接                                            | 存放路径 (`ComfyUI/models/`) | 作用                                                         | 大小           |
| :--------------------- | :---------------------------------------------------------- | :----------------------------------------------------------- | :--------------------------- | :----------------------------------------------------------- | :------------- |
| **🎬 视频主模型**       | `Minimax-h3-Singularity-ref2va-v2-Pruned-Q3_K_M.gguf`       | [Abiray/...-GGUF](https://huggingface.co/Abiray/Minimax-h3-Singularity-V2-Pruned-GGUF/blob/main/Minimax-h3-Singularity-ref2va-v2-Pruned-Q3_K_M.gguf) | `diffusion_models/`          | 视频生成的核心（文生视频/图生视频/参考生视频）。Q3_K_M 是 12GB 显存下最稳妥的量化版。 | **8.9 GB**     |
| **🖼️ 图片主模型**       | `minimax_h3_image_pruned_w4a8.safetensors`                  | [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/blob/main/diffusion_models/minimax_h3_image_pruned_w4a8.safetensors) | `diffusion_models/`          | 图片生成的核心（文生图）。W4A8 是 4-bit 权重激活量化，比 INT8 版（21GB）更适合 12GB 显存。 | **12.55 GB**   |
| **📝 文本编码器**       | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`              | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | `text_encoders/`             | **图片和视频共用**。将文本提示词转换为模型能理解的语义向量。NVFP4 量化在 12GB 卡上比 INT8 版本（25GB+）更容易加载。 | **15.7 GB**    |
| **🎞️ 视频 VAE**         | `minimax_h3_video_vae_int8_convrot.safetensors`             | [Comfy-Org/MiniMax-H3/vae](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | `vae/`                       | 将视频潜空间数据解码为可视画面。INT8 量化版比 FP16（5.2GB）更省显存。 | **2.8 GB**     |
| **🔊 音频 VAE**         | `minimax_h3_audio_vae_fp32.safetensors`                     | [Comfy-Org/MiniMax-H3/vae](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_audio_vae_fp32.safetensors) | `vae/`                       | **视频生成专用**，用于解码原生立体声音频。体积很小，保留 FP32 精度即可。 | **0.6 GB**     |
| **🖼️ 图片 VAE**         | `minimax_h3_image_vae_fp16.safetensors`                     | [Comfy-Org/MiniMax-H3-Image/vae](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/blob/main/vae/minimax_h3_image_vae_fp16.safetensors) | `vae/`                       | **图片生成专用**，将图片潜空间数据解码为最终像素图像。       | **1.17 GB**    |
| **⚡ 加速 LoRA** (可选) | `minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors` | [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) | `loras/`                     | 将视频采样步数降至 8 步，大幅缩短生成时间。**注意**：此 LoRA 可能需要配合未剪枝模型，如果使用 Q3_K_M 剪枝模型报错，可先跳过它。 | ~0.5 GB (估算) |



整合起来，你的 `ComfyUI/models/` 文件夹结构最终会是这样的：

```text
ComfyUI/
└── models/
    ├── diffusion_models/
    │   ├── Minimax-h3-Singularity-ref2va-v2-Pruned-Q3_K_M.gguf   # 视频主模型
    │   └── minimax_h3_image_pruned_w4a8.safetensors              # 图片主模型
    │
    ├── text_encoders/
    │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors          # 图片+视频共用
    │
    ├── vae/
    │   ├── minimax_h3_video_vae_int8_convrot.safetensors         # 视频 VAE
    │   ├── minimax_h3_audio_vae_fp32.safetensors                 # 音频 VAE
    │   └── minimax_h3_image_vae_fp16.safetensors                 # 图片 VAE
    │
    └── loras/
        └── minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors  # 加速 LoRA
```



```text
====================================================================
【第一阶段：共用文本处理】 (图片和视频共用这一条线)
====================================================================
                  【加载 CLIP】 (Load CLIP)
                 (选择模型: qwen3vl_32b_nvfp4)
                            │
                            ▼
                 【CLIP 文本编码】 (CLIP Text Encode)
                 (输入正向提示词，比如“一只猫在跳舞”)
                            │
                (输出: 条件 Conditioning 连线)
                            │
            ┌───────────────┴───────────────┐
            │ (供文生图使用)                │ (供文生视频使用)
            ▼                               ▼

====================================================================
【第二阶段：文生图流程 (Text-to-Image)】 
====================================================================
   【加载扩散模型】 (Load Diffusion Model)          【加载 VAE】 (Load VAE)
 (选择: image_pruned_w4a8.safetensors)            (选择: image_vae_fp16)
            │                                           │
            │                                           │
            ▼                                           ▼
┌───────────────────────────────────────────────────────────────────┐
│             【MiniMax H3 图像条件】 (Image Conditioning)          │
│                                                                   │
│  输入1: 模型 (Model) <── (来自上方 加载扩散模型)                  │
│  输入2: 正向条件 (Positive) <── (来自左侧 CLIP 文本编码)          │
│  输入3: VAE <── (来自上方 加载 VAE)                               │
└───────────────────────────────┬───────────────────────────────────┘
                                │ (输出: 处理后的 模型 和 条件)
                                ▼
                          【K采样器】 (KSampler) 
                   (设置: 步数 6, CFG 1, 不用负面提示词)
                                │
                                │ (输出: 潜空间 Latent)
                                ▼
                           【VAE 解码】 (VAE Decode)
                   (输入: 潜空间 和 图片 image_vae_fp16)
                                │
                                ▼
                           【保存图像】 (Save Image)

====================================================================
【第三阶段：文生视频流程 (Text-to-Video)】
====================================================================
【Unet加载器 GGUF】      【加载 VAE】(视频)              【加载 VAE】(音频)
  (Unet Loader GGUF)        (Load VAE)                     (Load VAE)
 (选择: Q3_K_M.gguf)    (选择: video_vae_int8)        (选择: audio_vae_fp32)
        │                         │                            │
        │                         │                            │
        ▼                         ▼                            ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                     【MiniMax H3 文生视频】 (Text to Video)               │
│                                                                           │
│  输入1: 模型 (Model) <── (来自左侧 Unet GGUF 加载器)                      │
│  输入2: 正向条件 (Positive) <── (来自第一阶段 CLIP 文本编码)              │
│  输入3: 视频 VAE <── (来自上方 视频 VAE)                                  │
│  输入4: 音频 VAE <── (来自上方 音频 VAE)                                  │
│  节点设置: 分辨率(如768P), 帧数(如81帧/约5秒)                             │
└─────────────────────────────────────┬─────────────────────────────────────┘
                                      │ (输出: 混合潜空间 Latent)
                                      ▼
                                【K采样器】 (KSampler)
                          (设置: 步数 4或8, 配合 Turbo LoRA 使用)
                                      │
                                      │ (输出: 混合潜空间)
                                      ▼
                               【VAE 解码】 (VAE Decode)
                         (输入: 潜空间 和 视频 video_vae_int8)
                                      │
                                      │ (输出: 图像序列帧)
                                      ▼
                               【VHS视频合并】 (Video Combine)
                     (输入: 图像序列；在此节点内设置帧率和音频合并)
                                      │
                                      ▼
                                 (生成 .mp4 视频)
```



```text
====================================================================
【本地文生视频流程 - 极简版】 (需要安装 ComfyUI-MiniMaxH3-Easy)
====================================================================

 ┌───────────────────────────────────────┐
 │      【Easy Loader】(简易加载器)      │
 │                                       │
 │  1. 选: Q3_K_M.gguf (视频主模型)      │
 │  2. 选: qwen3vl_32b_nvfp4 (文本编码)  │
 │  3. 选: video_vae_int8 (视频 VAE)     │
 │  4. 选: audio_vae_fp32 (音频 VAE)     │
 │  *(提示: 它会把模型自动分配到对应端口)*│
 └──────┬───────────────┬────────────────┘
        │               │
        │ (模型)        │ (VAE & CLIP)
        ▼               ▼
 ┌─────────────┐   ┌───────────────────────┐
 │【CLIP文本编码】│   │【MiniMax H3 Easy】生成节点│
 │ (Prompt)    ├──>│                       │
 │输入: "小猫跳舞"│   │ 模式: (选Text/参考模式)│
 └─────────────┘   │                       │
                   │ ⚠️注意: 图片/视频输入口 │
                   │ 必须悬空 (不连任何线)  │
                   └──────────┬────────────┘
                              │ (输出: Latent / 潜空间)
                              ▼
                        【K采样器】(KSampler)
                   (设置: 步数 4或8, 配合 Turbo LoRA)
                              │
                              ▼
                     【VAE 解码】 (VAE Decode)
                   (输入: 潜空间 和 视频 VAE)
                              │
                              ▼
                    【VHS 视频合并】(Video Combine)
                    (输入: 图像序列, 生成 mp4)
```

```text
====================================================================
【本地文生视频流程 - 原生节点版】 (无需额外整合插件)
====================================================================

【Unet加载器 GGUF】      【加载 CLIP】                【加载 VAE】x2
 (Unet Loader GGUF)     (Load CLIP)                (Load VAE)
 (选择: Q3_K_M.gguf)  (选择: qwen3vl_32b)         (视频VAE + 音频VAE)
        │                    │                          │
        │                    ▼                          │
        │            【CLIP文本编码】                     │
        │            (输入正向提示词)                     │
        │                    │                          │
        ▼                    ▼                          ▼
┌──────────────────────────────────────────────────────────────┐
│        【MiniMaxH3ImageToVideo】 (视频生成核心节点)          │
│                                                              │
│ 输入1: 模型 <── (来自 GGUF 加载器)                           │
│ 输入2: 正向条件 <── (来自 CLIP 文本编码)                     │
│ 输入3: 视频VAE <── (来自 VAE 加载器)                         │
│ 输入4: 音频VAE <── (来自 VAE 加载器)                         │
│                                                              │
│ ⚠️ 关键点: 虽然节点名叫 ImageToVideo，但在文生视频时，       │
│    它的 "Image" 和 "Start Image" 等输入口全部【留空不连】！  │
│    它就会自动回退到纯文本生成模式。                          │
└──────────────────────────────┬───────────────────────────────┘
                               │ (输出: Latent 潜空间)
                               ▼
                         【K采样器】(KSampler)
                   (设置: 步数 4或8, 不使用负面提示词)
                               │
                               ▼
                        【VAE 解码】 (VAE Decode)
                      (输入: 潜空间 和 视频 VAE)
                               │
                               ▼
                       【VHS 视频合并】(Video Combine)
                       (输入: 图像序列, 生成 mp4)
```



```text
====================================================================
【基础模型加载区】
====================================================================
                    【加载 CLIP】 (Load CLIP)
               (选择: qwen3vl_32b_nvfp4.safetensors)
                            │
                            ▼ (输出: CLIP)
                  【MiniMax H3 图像转视频】
                  (注意：首帧、末帧 留空不连！)
                            │
                            ├─(输出: 条件 Positive)─────────┐
                            ├─(输出: 潜空间 Latent)─────────┼──┐
                            │                               │  │
【加载 VAE】(视频) ──> (vae输入)                            │  │
 (选择: video_vae_int8)                                     │  │
                                                            │  │
【加载 VAE】(音频) ──(此流程暂不用，留作备用)               │  │
 (选择: audio_vae_fp32)                                     │  │
                                                            │  │
【Unet 加载器 (GGUF)】                                      │  │
 (选择: Q3_K_M.gguf)                                        │  │
       │                                                    │  │
       ▼ (输出: 模型 Model)                                 │  │
                                                        ┌───┘  │
                                                        ▼      │
                                                  【K采样器】  │
                                                (KSampler)     │
                                                  ▲            │
                                                  │            │
  (若有加速LoRA，接在模型和采样器之间)            │            │
  [加载 LoRA] -> [应用 LoRA] ───────> (model输入)  │            │
                                                  │            │
                          (positive输入) <────────┘            │
                          (latent_image输入) <─────────────────┘

====================================================================
【解码与保存区】
====================================================================
【K采样器】(KSampler) 
       │
       ▼ (输出: 潜空间 Latent)
【VAE 解码】 (VAE Decode)
 (输入: 潜空间 和 视频 VAE)
       │
       ▼ (输出: IMAGE 图像序列)
【VHS 视频合并】 (Video Combine)
 (输入: 图像序列, 设置帧率为24)
       │
       ▼
   (生成 .mp4 视频)
```