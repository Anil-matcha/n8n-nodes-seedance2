# n8n-nodes-seedance2: ByteDance Seedance 2.0 & Seedance 2 Mini AI Video Generation Node for n8n

Integrate **ByteDance Seedance 2.0** and **Seedance 2 Mini** into your **n8n** workflows for high-quality **AI video generation**. This community node allows you to automate **Text-to-Video**, **Image-to-Video**, **Video Extension**, and the new lightweight **Seedance 2 Mini** model directly within your no-code automation pipeline. If you are just looking for the Python API check this [Seedance 2 API](https://github.com/Anil-matcha/Seedance-2-API)

![Seedance 2.0 n8n Node](https://muapi.ai/muapi-logo.svg?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2)

## Related Projects

- [Seedance-2.5-API](https://github.com/SamurAIGPT/Seedance-2.5-API) — Python wrapper for the Seedance 2.5 API — text-to-video, image-to-video, character consistency
- [Seedance-3-API](https://github.com/Anil-matcha/Seedance-3-API) — companion project for the next Seedance API generation.
- [Seedance-2-Spicy-API](https://github.com/Anil-matcha/Seedance-2-Spicy-API) — Python SDK and MCP server for the relaxed-moderation Seedance 2 Spicy / 2 Mini Spicy tier.
- [Seedance-2.5-Spicy-API](https://github.com/Anil-matcha/Seedance-2.5-Spicy-API) — Python SDK and MCP server for the relaxed-moderation Seedance 2.5 Spicy tier.

- [n8n-nodes-muapi](https://github.com/SamurAIGPT/n8n-nodes-muapi) — n8n community nodes for 60+ MuAPI models including Seedance
- [seedance-2-generator](https://github.com/SamurAIGPT/seedance-2-generator) — Ready-made Next.js SaaS for Seedance 2 generation
- [seedance2-comfyui](https://github.com/Anil-matcha/seedance2-comfyui) — Run Seedance 2 inside ComfyUI
- [seedance2.5-comfyui](https://github.com/Anil-matcha/seedance2.5-comfyui) — Native Seedance 2.5 ComfyUI custom nodes and example workflows
- [awesome-seedance-2.5-api-prompts](https://github.com/Anil-matcha/awesome-seedance-2.5-api-prompts) — Curated Seedance 2.5 API guide, prompts, camera controls, and video generation examples
- [seedance-2-mcp](https://github.com/Anil-matcha/seedance-2-mcp) — Focused MCP server for calling Seedance 2 from AI assistants
- [seedance-2.5-mcp](https://github.com/Anil-matcha/seedance-2.5-mcp) — MCP server for generating Seedance 2.5 Preview videos through MuAPI.
- [awesome-seedance-motion-control-api](https://github.com/Anil-matcha/awesome-seedance-motion-control-api) — Seedance 2 & 2.5 Motion Control API guide — recast a performance video with new performers while preserving motion, camera, and location

## About

This node is a specialized version of the [MuAPI n8n community node](https://github.com/SamurAIGPT/n8n-nodes-muapi), optimized specifically for **Seedance 2.0**. For access to all generative AI models (Flux, Wan, Suno, etc.), please check out the main [n8n-nodes-muapi](https://github.com/SamurAIGPT/n8n-nodes-muapi) repository.

## Why use n8n-nodes-seedance2?

Seedance 2.0 and Seedance 2 Mini are cutting-edge multimodal video generation models by ByteDance. This node makes both accessible to n8n users, enabling:
- **Cinematic AI Video:** Transform text prompts into stunning realistic videos with Seedance 2.0.
- **Seedance 2 Mini:** Fast, affordable video generation at ~$0.073/sec — perfect for high-volume n8n pipelines and automated content workflows.
- **Dynamic Animation:** Animate static images into lifelike sequences.
- **AI Video Extension:** Continue existing videos seamlessly with visual and audio consistency.
- **Watermark Removal:** Pro-level watermark removal using LaMa AI inpainting.
- **Native Audio-Video Sync:** Generate videos with perfectly synced audio.

## Key Features

- **Text-to-Video (T2V):** High-resolution video output from simple descriptions using Seedance 2.0 or Seedance 2 Mini.
- **Image-to-Video (I2V):** Precise animation of start/end frames.
- **Seedance 2 Mini T2V & I2V:** Lightweight model for fast, cost-effective generation — ideal for bulk automation in n8n.
- **Advanced Controls:** Configure aspect ratios (16:9, 9:16, 1:1) and poll settings.
- **Watermark Remover:** Automated mask detection and artifact-free inpainting.

## Installation

### For n8n Cloud or Desktop

1. Go to **Settings > Community Nodes**.
2. Click **Install a node**.
3. Enter `n8n-nodes-seedance2`.
4. Click **Install**.

### For Self-Hosted n8n

In your n8n installation directory, run:
```bash
npm install n8n-nodes-seedance2
```

## How to Configure

1. Get your **MuAPI API Key** at [muapi.ai/access-keys](https://muapi.ai/access-keys?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2).
2. Add the **Seedance 2.0** node to your n8n canvas.
3. Create a new credential and paste your API Key.
4. Select your generation category and model.
5. Run the node and automate your content creation!

## Optimized Keywords

n8n community node, seedance, seedance 2.0, seedance 2 mini, seedance 2 mini n8n, bytedance, ai video generation, text to video, image to video, generative ai, sora alternative, ai automation, video ai, workflow automation, muapi, byte dance, ai video extension, watermark remover, no code ai, video editor ai, low code automation, multimodal ai, seedance mini, seedance 2 mini api

---

**Built with ❤️ for the n8n community.** For support, visit [muapi.ai](https://muapi.ai?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2).

## 🧪 Try in the Muapi Playground

Don't have n8n set up? Test the models directly in the browser:

| Model | Image-to-Video | Text-to-Video |
|-------|---------------|---------------|
| Seedance 2.0 Mini *(coming soon)* | [Playground](https://muapi.ai/playground/seedance-2.0-mini-image-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) | [Playground](https://muapi.ai/playground/seedance-2.0-mini-text-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) |
| Seedance 2.1 *(coming soon)* | [Playground](https://muapi.ai/playground/seedance-2.1-image-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) | [Playground](https://muapi.ai/playground/seedance-2.1-text-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) |
| Seedance 2.5 *(coming soon)* | [Playground](https://muapi.ai/playground/seedance-2.5-image-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) | [Playground](https://muapi.ai/playground/seedance-2.5-text-to-video?utm_source=github&utm_medium=readme&utm_campaign=n8n-nodes-seedance2) |
