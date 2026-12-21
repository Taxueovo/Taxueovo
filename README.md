<!--
  Profile README · github.com/Taxueovo
  Bilingual engineering profile aligned with current full-stack AI Agent, Multimodal & DL stack
-->

<p align="center">
  <img src=".github/assets/profile-hero.svg" width="100%" alt="Taxueovo — AI Agent Systems & Deep Learning Engineer" />
</p>

<p align="center">
  <a href="#focus">Focus</a>
  · <a href="#tech-stack">Tech Stack</a>
  · <a href="#featured-projects">Featured Projects</a>
  · <a href="#research-tooling">Research &amp; Tooling</a>
</p>

---

<a id="focus"></a>
## 🎯 Focus / 关注方向

- **AI Agent Systems & Runtime Architecture**：构建脱离单一框架束缚的常驻 Agent Harness、多智能体编排（`LangGraph` / Planner-Workers）、`MCP` 工具生态、混合记忆检索（`SQLite FTS5` + 向量召回）、确定性护栏与回归门禁驱动的受控自愈机制。
- **Applied Deep Learning & Multimodal Post-Training**：面向复合材料视觉检测的深度学习模型（`PyTorch` / `ConvNeXt` / `DINOv3` / 异方差不确定性估计），以及本地语音合成微调（`Qwen3-TTS` BF16 LoRA SFT）与离线多模态感知管线。
- **Full-Stack, Native Desktop & Scientific Engineering**：`FastAPI`、`TypeScript` / `React 19`、`Cloudflare Workers + D1`、`PySide6` / `Electron` 原生桌面客户端，以及可复现的学术出版级矢量图表（`Matplotlib`）与 3D 渲染管线（`Blender` / `bpy`）。

---

<a id="tech-stack"></a>
## 🛠️ Tech Stack / 技术栈

**🤖 Agent Systems, Orchestration & Memory**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-181717?style=flat-square)
![RAG](https://img.shields.io/badge/Hybrid_RAG-2456D1?style=flat-square)
![SQLite FTS5](https://img.shields.io/badge/SQLite_FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6B46C1?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright_CDP-2EAD33?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_%2F_Gemini_APIs-412991?style=flat-square&logo=openai&logoColor=white)

**🧠 Deep Learning, Computer Vision & Speech**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=000)
![LoRA SFT](https://img.shields.io/badge/LoRA_%2F_SFT-0F766E?style=flat-square)
![ConvNeXt](https://img.shields.io/badge/ConvNeXt-00549F?style=flat-square)
![DINOv3](https://img.shields.io/badge/DINOv3-7C3AED?style=flat-square)
![Qwen3-TTS](https://img.shields.io/badge/Qwen3--TTS-5B21B6?style=flat-square)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV_%2F_FFmpeg-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**🌐 Full-Stack, Desktop & Edge**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Drizzle](https://img.shields.io/badge/D1_%2F_Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=000)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-2B2E3A?style=flat-square&logo=electron&logoColor=9FEAF9)

**📐 Scientific Visualization & Tooling**

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Blender](https://img.shields.io/badge/Blender_Cycles-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

<a id="featured-projects"></a>
## 🚀 Featured Projects / 精选项目

### ⚙️ Shaft-Machining-Planner

面向电机轴加工工艺规划的生产级 Agent：输入轴类几何特征，经 **LangGraph** 编排 + **RAG 检索**（工艺手册与案例库）生成可验证的工序路线，并导出标准工艺卡片 Excel。

Production-grade machining process planning for motor shafts — a LangGraph workflow with RAG-grounded routing, machine/tool capability filtering, rule-based verification, and exportable process cards.

- **Stack**：`Python` · `FastAPI` · `LangGraph` · `ChromaDB` · `Jinja2`
- **Highlights**：支持键槽 / 花键 / 齿轮 / 内孔 / 锥度特征解析；机床与刀具能力约束过滤；可选人机协同（HITL）复核节点与清晰工程边界

[![View on GitHub](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Taxueovo/Shaft-Machining-Planner)
[![CI](https://img.shields.io/github/actions/workflow/status/Taxueovo/Shaft-Machining-Planner/ci.yml?branch=main&style=flat-square&label=tests)](https://github.com/Taxueovo/Shaft-Machining-Planner/actions/workflows/ci.yml)

---

### 🧩 Hsin *(Private Architecture)*

个人主研的宿主机常驻多通道 AI Agent 运行时架构：将核心推理循环、工具生态、记忆引擎、原生桌面客户端与自愈机制解耦为独立守护内核（Host Harness），探索长程稳定、低延迟的个人智能体系统工程。

A host-resident, multi-channel personal AI agent runtime decoupling core cognition, tool execution, memory, desktop clients, and autonomous self-healing into an independent daemon.

- **Stack**：`Python (asyncio)` · `MCP` · `SQLite FTS5 + BGE` · `Qwen3-TTS (BF16 LoRA SFT)` · `SenseVoice ONNX` · `PySide6` · `Electron` · `Playwright CDP`
- **Highlights**：
  - **Independent Host Harness**：HTTP / WebSocket 事件总线 + 原生 `/mcp` 工具注册与按需发现 + 常驻热流式会话池 + 快/慢异步双轨工单执行
  - **Evidence-Grounded Hybrid Memory**：`SQLite FTS5` + 本地 `BGE` 混合检索、带原文证据的时效事件账本、以及群域→私域单向隐私隔离边界
  - **Local Multimodal & App Runtime**：自微调 `Qwen3-TTS-1.7B` 本地语音服务 + 离线语音识别 + `PySide6` / `Electron` 沙盒桌面应用监管与 Win32 后台截图验收
  - **Controlled Self-Healing**：进程外看门狗 + 分级受控热修（白名单补丁须通过全量回归门禁，带独立脱离进程回滚）

![Private Architecture](https://img.shields.io/badge/Status-Private_Repository-2B4C7E?style=flat-square)

---

### 🤖 Sharable-Agent-Crew

用 **Planner + Workers** 团队模式构建多 Agent 协作工作流：实时可视化展示协作各阶段（`Planning → Working → Review → Final`），支持通过链接与访问码发布不可变、可运行的只读体验版本。

Build and share **Planner + Workers** AI agent teams — watch every collaboration phase live, intervene mid-run, and publish immutable runnable versions via link and access code.

- **Stack**：`TypeScript` · `React 19` · `Vite` · `Cloudflare Workers` · `D1 (Drizzle)` · OpenAI-compatible gateway
- **Highlights**：全流程协作流水可视化、支持中途干预与重规划、附件与运行历史追踪、边缘无服务器部署

[![View on GitHub](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Taxueovo/Sharable-Agent-Crew)
[![CI](https://img.shields.io/github/actions/workflow/status/Taxueovo/Sharable-Agent-Crew/ci.yml?branch=main&style=flat-square&label=build)](https://github.com/Taxueovo/Sharable-Agent-Crew/actions/workflows/ci.yml)

---

<a id="research-tooling"></a>
## 🔬 Research & Scientific Tooling / 科研与学术工具

| Project | Focus & Highlights | Stack |
| :--- | :--- | :--- |
| **[Prepreg-Fiber-Orientation](https://github.com/Taxueovo/Prepreg-Fiber-Orientation)** | 碳纤维预浸料表面纤维取向角回归研究代码：结合 `ConvNeXt-Tiny`（可选 `DINOv3` 自监督初始化）、取向感知注意力、环形 FFT 频域分支与异方差不确定性估计。 | `PyTorch 2.x` · `ConvNeXt` · `DINOv3` · `FFT` |
| **[Paper-Figures](https://github.com/Taxueovo/Paper-Figures)** | 面向学术论文的出版级图表生成 CLI 与 Agent Skill：严格基于真实 CSV/JSON 数据，内置 IEEE / Nature / Elsevier / ACM 预设，确定性输出经校验的 `PDF + SVG + 300-DPI PNG` 三件套。 | `Python` · `Matplotlib` · `CLI` · `Agent Skill` |

---

<div align="center">
  <sub>📍 大连 · Dalian, China &nbsp;·&nbsp; 欢迎交流合作 · Open to collaborations &amp; internships</sub>
  <br/>
  <sub><em>P.S. I do like algorithms — I just prefer the ones that ship. 😉</em></sub>
</div>
