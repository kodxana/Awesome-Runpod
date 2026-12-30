# Awesome Runpod [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/95939477?s=200&v=4" alt="Awesome Runpod Logo" width="200" />
</p>

<p align="center">
  <strong>A curated list of amazing Runpod projects, libraries, and resources</strong>
</p>

<p align="center">
  <a href="https://github.com/kodxana/Awesome-Runpod/stargazers"><img src="https://img.shields.io/github/stars/kodxana/Awesome-Runpod?style=flat-square" alt="Stars Badge"/></a>
  <a href="https://github.com/kodxana/Awesome-Runpod/network/members"><img src="https://img.shields.io/github/forks/kodxana/Awesome-Runpod?style=flat-square" alt="Forks Badge"/></a>
  <a href="https://github.com/kodxana/Awesome-Runpod/pulls"><img src="https://img.shields.io/github/issues-pr/kodxana/Awesome-Runpod?style=flat-square" alt="Pull Requests Badge"/></a>
  <a href="https://github.com/kodxana/Awesome-Runpod/issues"><img src="https://img.shields.io/github/issues/kodxana/Awesome-Runpod?style=flat-square" alt="Issues Badge"/></a>
  <a href="https://github.com/kodxana/Awesome-Runpod/graphs/contributors"><img alt="GitHub contributors" src="https://img.shields.io/github/contributors/kodxana/Awesome-Runpod?style=flat-square"></a>
  <a href="https://github.com/kodxana/Awesome-Runpod/blob/master/LICENSE"><img src="https://img.shields.io/github/license/kodxana/Awesome-Runpod?style=flat-square" alt="License Badge"/></a>
</p>

## Contents

- [Tools](#tools)
- [Templates](#templates)
- [Serverless Workers](#serverless-workers)
- [Resources](#resources)
- [Video Tutorials](#video-tutorials)
- [Contributing](#contributing)

## Tools

| Tool                | Description                          | Author                                             | Stars |
|---------------------|--------------------------------------|----------------------------------------------------| ----- |
| [runpodctl]         | Runpod CLI for pod management        | [runpod](https://github.com/runpod)                | ![GitHub stars](https://img.shields.io/github/stars/runpod/runpodctl?style=social) |
| [runpod-python]     | Python library for Runpod API & SDK  | [runpod](https://github.com/runpod)                | ![GitHub stars](https://img.shields.io/github/stars/runpod/runpod-python?style=social) |
| [runpodkit]         | Zero-dependency pod control for Python, Bash & CLI; stale-port & double-billing safe | [kcherry497](https://github.com/kcherry497) | ![GitHub stars](https://img.shields.io/github/stars/kcherry497/runpod-kit?style=social) |
| [runpod-llm-starter] | Desktop console: deploy an Ollama LLM on a GPU pod and chat with it privately over Tailscale (no public port) | [kcherry497](https://github.com/kcherry497) | ![GitHub stars](https://img.shields.io/github/stars/kcherry497/runpod-llm-starter?style=social) |

[runpodctl]: https://github.com/runpod/runpodctl
[runpod-python]: https://github.com/runpod/runpod-python
[runpodkit]: https://github.com/kcherry497/runpod-kit
[runpod-llm-starter]: https://github.com/kcherry497/runpod-llm-starter

## Templates

| Template | Description | Author | Repository |
|----------|-------------|--------|------------|
| [Codecanvas] | The blank slate for your runpod, define your own dependencies and enjoy a machine with Jupyter, VSCode and Conda preinstalled. Environment survives reboots. | [Henk717] | No Github Repo
| [Codecanvas NPE] | Same as the above but without the persistent environment. | [Henk717] | No Github Repo |
| [EveryDream2] | General fine tuning for Stable Diffusion | [victorchall] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/victorchall/EveryDream2trainer) ![GitHub stars](https://img.shields.io/github/stars/victorchall/EveryDream2trainer?style=social) |
| [HearmemanAI ComfyUI All-in-One] | One ComfyUI pod with MiniMax H3, Wan 2.2, LTX 2.5, Qwen Image, Krea 2, Z-Image and more. Pick models in a web app and they install with tested workflows. | [HearmemanAI] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/Hearmeman24/comfyui-aio-template) ![GitHub stars](https://img.shields.io/github/stars/Hearmeman24/comfyui-aio-template?style=social) |
| [HearmemanAI ComfyUI templates] | One-click ComfyUI pod templates for Wan 2.2, Qwen Image, MiniMax H3 and LTX 2.5, with bundled workflows and optional model sets. | [HearmemanAI] | [![Templates Catalog](https://img.shields.io/badge/Templates-Catalog-blue?style=flat-square)](https://hearmemanai.com/runpod-templates/) |
| [InvokeAI] | A Stable Diffusion Toolkit | [invoke-ai] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/invoke-ai/InvokeAI) ![GitHub stars](https://img.shields.io/github/stars/invoke-ai/InvokeAI?style=social) |
| [KoboldCpp] | A powerful GGUF based backend for Text Generation, Image Generation/Recognition and more. Comes bundled with the flexible KoboldAI Lite WebUI and KoboldAI/OpenAI API support.| [KoboldAI] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/lostruins/koboldcpp) ![GitHub stars](https://img.shields.io/github/stars/lostruins/koboldcpp?style=social) |

[Codecanvas]: https://henk.tech/ccrunpod
[Codecanvas NPE]: https://henk.tech/ccnperunpod
[EveryDream2]: https://runpod.io/console/deploy?template=cpl3xoknjz&ref=vfker49t
[HearmemanAI ComfyUI All-in-One]: https://get.runpod.io/comfyui-all-in-one
[InvokeAI]: https://www.runpod.io/gsc?template=vm19ukkycf
[KoboldCpp]: https://koboldai.org/runpodcpp
[HearmemanAI ComfyUI templates]: https://hearmemanai.com/runpod-templates/

[victorchall]: https://github.com/victorchall
[invoke-ai]: https://github.com/invoke-ai
[KoboldAI]: https://koboldai.com
[Henk717]: https://github.com/henk717
[HearmemanAI]: https://hearmemanai.com/

## Serverless Workers

| Worker | Description | Author | Repository |
|--------|-------------|--------|------------|
| [Aphrodite Engine Worker] | Runpod Serverless worker for Aphrodite Engine | [joachimchauvet] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/joachimchauvet/worker-aphrodite-engine) ![GitHub stars](https://img.shields.io/github/stars/joachimchauvet/worker-aphrodite-engine?style=social) |
| [DreamBooth Worker] | Runpod Serverless worker for the DreamBooth endpoint | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-dreambooth) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-dreambooth?style=social) |
| [Diffusion-Pipe LoRA Trainer] | Multi-model LoRA trainer (SDXL, Wan 2.1/2.2, FLUX.1-dev) with diffusion-pipe and Deepspeed pipeline parallelism | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-diffusion-pipe-trainer) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-diffusion-pipe-trainer?style=social) |
| [DeOldify worker] | Runpod Serverless worker for the restoration of old photos endpoint | [kodxana] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/kodxana/worker-deoldify) ![GitHub stars](https://img.shields.io/github/stars/kodxana/worker-deoldify?style=social) |
| [FramePack F1 Image-to-Video] | Headless official FramePack-F1 image-to-video: start image + motion prompt, returns a 30 fps MP4; no Gradio | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-framepack) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-framepack?style=social) |
| [GPT-SoVITS Voice Cloning Trainer] | Few-shot GPT-SoVITS voice training (v2ProPlus, v2Pro, v5turbo LoRA) from a zip of short audio clips; returns a SoVITS .pth and a GPT .ckpt | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-gpt-sovits-trainer) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-gpt-sovits-trainer?style=social) |
| [JoyCaption Batch Captioner] | Batch-caption images for LoRA / diffusion datasets with official JoyCaption Beta One; returns sidecar .txt + captions.json | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-joycaption) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-joycaption?style=social) |
| [Kandinsky Worker] | Runpod worker for the Kandinsky endpoint | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-kandinsky) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-kandinsky?style=social) |
| [Kokoro TTS Worker] | Kokoro-82M text-to-speech with an OpenAI-compatible /v1/audio/speech API, 54 voices in 8 languages, weights baked into the image | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-kokoro-tts) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-kokoro-tts?style=social) |
| [LLaMA-Factory Trainer] | Headless LlamaFactory v0.9.5 LoRA/QLoRA fine-tuning (SFT, DPO, ORPO, SimPO, KTO) from a YAML or form fields; returns an adapter | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-llama-factory) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-llama-factory?style=social) |
| [Qwen-VL Batch Captioner] | Batch-caption images for LoRA / diffusion datasets with official Qwen3-VL-4B-Instruct; returns sidecar .txt + captions.json, optional short VQA | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-qwen-vl-caption) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-qwen-vl-caption?style=social) |
| [Qwen3-VL Document / OCR API] | OpenAI-compatible Qwen3-VL-4B-Instruct API via vLLM for OCR, documents, VQA, and screenshots; batch jobs return a JSON manifest, not sidecar .txt | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-qwen3-vl-api) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-qwen3-vl-api?style=social) |
| [RVC Voice Conversion Trainer] | Train official RVC (v2, 40 kHz, F0=rmvpe) from a zip of one speaker's audio; returns inference-ready .pth + .index | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-rvc-trainer) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-rvc-trainer?style=social) |
| [RVC Serverless] | Simple RVC Serverless Endpoint for Runpod built upon Mangio-RVC-Fork | [chavinlo] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/chavinlo/rvc-runpod) ![GitHub stars](https://img.shields.io/github/stars/chavinlo/rvc-runpod?style=social) |
| [SeedVR2 Upscale] | Batch upscale and restore videos and photos with official SeedVR2 (one-step); send an image, video, or zip and get same-type files plus results.json | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-seedvr2-upscale) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-seedvr2-upscale?style=social) |
| [Serverless GGML] | GGML Worker image for streaming predictions from large language models quantized with GGML | [OpenAccess-AI-Collective] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/OpenAccess-AI-Collective/servereless-runpod-ggml) ![GitHub stars](https://img.shields.io/github/stars/OpenAccess-AI-Collective/servereless-runpod-ggml?style=social) |
| [Stable Diffusion v1 Worker] | Runpod worker for all Stable Diffusion v1 endpoints | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-stable_diffusion_v1) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-stable_diffusion_v1?style=social) |
| [Stable Diffusion v2 Worker] | Runpod worker for the Stable Diffusion v2 endpoints | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-stable_diffusion_v2) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-stable_diffusion_v2?style=social) |
| [TabbyAPI EXL3 Worker] | Fast OpenAI-compatible API for large LLMs in EXL3 quants via official TabbyAPI + ExLlamaV3; default Qwen3-8B-exl3 4.0bpw on 24 GB | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-tabbyapi) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-tabbyapi?style=social) |
| [Template Worker] | A simple worker that can be used as a starting point to build your own custom Runpod Endpoint API worker | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-template) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-template?style=social) |
| [Unsloth Fine-Tuning Worker] | Unsloth LoRA / QLoRA fine-tuning of Hugging Face LLMs from a chat or alpaca dataset, returns a LoRA adapter | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-unsloth-finetune) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-unsloth-finetune?style=social) |
| [Video LoRA Trainer] | Train Wan 2.1 / Wan 2.2 LoRAs with musubi-tuner from a zip of videos or images; returns a .safetensors LoRA | [prilojject] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/prilojject/runpod-video-lora-trainer) ![GitHub stars](https://img.shields.io/github/stars/prilojject/runpod-video-lora-trainer?style=social) |
| [Whisper Worker] | Whisper Worker for Runpod: Processing and transcribing audio with various Whisper models | [runpod-workers] | [![GitHub Repo](https://img.shields.io/badge/Repo-Github-brightgreen?style=flat-square&logo=github)](https://github.com/runpod-workers/worker-whisper) ![GitHub stars](https://img.shields.io/github/stars/runpod-workers/worker-whisper?style=social) |

[Aphrodite Engine Worker]: https://github.com/joachimchauvet/worker-aphrodite-engine
[DreamBooth Worker]: https://github.com/runpod-workers/worker-dreambooth
[Diffusion-Pipe LoRA Trainer]: https://github.com/prilojject/runpod-diffusion-pipe-trainer
[DeOldify worker]: https://github.com/kodxana/worker-deoldify
[FramePack F1 Image-to-Video]: https://github.com/prilojject/runpod-framepack
[GPT-SoVITS Voice Cloning Trainer]: https://github.com/prilojject/runpod-gpt-sovits-trainer
[JoyCaption Batch Captioner]: https://github.com/prilojject/runpod-joycaption
[Kandinsky Worker]: https://github.com/runpod-workers/worker-kandinsky
[Kokoro TTS Worker]: https://github.com/prilojject/runpod-kokoro-tts
[LLaMA-Factory Trainer]: https://github.com/prilojject/runpod-llama-factory
[Qwen-VL Batch Captioner]: https://github.com/prilojject/runpod-qwen-vl-caption
[Qwen3-VL Document / OCR API]: https://github.com/prilojject/runpod-qwen3-vl-api
[RVC Voice Conversion Trainer]: https://github.com/prilojject/runpod-rvc-trainer
[RVC Serverless]: https://github.com/chavinlo/rvc-runpod
[SeedVR2 Upscale]: https://github.com/prilojject/runpod-seedvr2-upscale
[Serverless GGML]: https://github.com/OpenAccess-AI-Collective/servereless-runpod-ggml
[Stable Diffusion v1 Worker]: https://github.com/runpod-workers/worker-stable_diffusion_v1
[Stable Diffusion v2 Worker]: https://github.com/runpod-workers/worker-stable_diffusion_v2
[TabbyAPI EXL3 Worker]: https://github.com/prilojject/runpod-tabbyapi
[Template Worker]: https://github.com/runpod-workers/worker-template
[Unsloth Fine-Tuning Worker]: https://github.com/prilojject/runpod-unsloth-finetune
[Video LoRA Trainer]: https://github.com/prilojject/runpod-video-lora-trainer
[Whisper Worker]: https://github.com/runpod-workers/worker-whisper

[runpod-workers]: https://github.com/runpod-workers
[kodxana]: https://github.com/kodxana
[chavinlo]: https://github.com/chavinlo
[OpenAccess-AI-Collective]: https://github.com/OpenAccess-AI-Collective
[joachimchauvet]: https://github.com/joachimchauvet
[prilojject]: https://github.com/prilojject
## Resources

| Resource                                  | Description                                  |
|-------------------------------------------|----------------------------------------------|
| [Getting Started with Runpod Serverless]  | Comprehensive guide to Runpod Serverless     |
| [Runpod Blog]                             | Official blog with tutorials and updates     |
| [Runpod Discord]                          | Community discussions and support            |
| [Runpod Documentation]                    | Official Runpod documentation                |

[Getting Started with Runpod Serverless]: https://trapdoor.cloud/getting-started-with-runpod-serverless/
[Runpod Blog]: https://blog.runpod.io/
[Runpod Discord]: https://discord.gg/cUpRmau42V
[Runpod Documentation]: https://docs.runpod.io/

## Video Tutorials

1. [Epic Web UI DreamBooth Update - New Best Settings](https://youtu.be/sRdtVanSRl4)
2. [Automatic1111 Stable Diffusion DreamBooth Guide](https://youtu.be/Tb4IYIYm4os)
3. [Training Midjourney Level Style Into SD 1.5 Model](https://youtu.be/m-UVVY_syP0)
4. [Runpod Fix For DreamBooth & xFormers](https://youtu.be/zA4LksIVas8)
5. [Ultimate Runpod Tutorial For Stable Diffusion](https://youtu.be/QN1vdGhjcRc)

## Contributing

Contributions are welcome! To add a project, template, or resource to the list:

1. Fork the repository
2. Create a new branch: `git checkout -b add-new-resource`
3. Add your resource to the appropriate section
4. Commit your changes: `git commit -am 'Add new resource'`
5. Push to the branch: `git push origin add-new-resource`
6. Submit a pull request

Alternatively, you can [open an issue](https://github.com/kodxana/Awesome-Runpod/issues/new) with the link and a brief description.

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

<p align="center">
  <sub>If you find this list helpful, consider giving it a ⭐️ on GitHub!</sub>
</p>
