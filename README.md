# 正念肥皂泡 · 实时原型

一个会“评估你是否平静”的助手：**呼吸和心跳数据驱动屏幕上的肥皂泡、配乐和语音，它越评估，平静越像压力。**

*Real-time prototype of "Mindfulness Soap Bubble": replayed physiological data drives a WebGL soap film, layered audio and an AI voice assistant in the browser.*

[**观看最终作品 →**](https://yifanzhang.dev/soap) · 张一蕃等人创作 · 2026

![过载阶段的泡泡](artifacts/thin-film-bubble-overload-live.png)

> 本仓库是前两版的实时原型和研发记录。最终影片改用离线物理模拟，成片与制作方法见作品页。

## 快速运行

需要 Node.js，不需要安装依赖，也不需要下载模型。

```bash
git clone --depth 1 https://github.com/ifmanzhang/PerformanceData_YifanZHANG.git
cd PerformanceData_YifanZHANG
npm start
```

打开 <http://127.0.0.1:4173>，点击“开始演出”。

## 它怎样工作

```mermaid
flowchart LR
  A[生理数据回放] --> B[时间线与压力值]
  B --> C[肥皂膜画面]
  B --> D[分层配乐]
  B --> E[语音提示]
```

- **画面**：在 GPU 上模拟膜厚、流速和表面活性剂，再由膜厚计算薄膜干涉色。
- **声音**：四条配乐音轨随压力值混合。
- **语音**：Qwen3.5 写提示语，Qwen3-TTS 合成。默认播放预生成的 99 条，也可以切换为本地实时生成。
- **结构**：约五分钟，分为安静进入、引导放松、评估、过载、结束五个阶段。

![薄膜干涉色的实时渲染](artifacts/soap-film-runs/run-33.png)

## 目录

| 路径 | 内容 |
|---|---|
| `mvp/` | 可运行的应用：前端、服务端、音频和预生成语音 |
| `scripts/` | 数据预处理、语音预生成、模型安装 |
| `data/` | 开源测试数据及说明 |
| `docs/` | 项目方案、研发日志、证据索引 |
| `artifacts/` | 迭代截图和测试报告 |

本地实时生成语音的配置见 [`mvp/README.md`](mvp/README.md)。

| 分支 | 内容 |
|---|---|
| `main` | 实时原型 |
| `codex/huang-clean-paper-reproduction` | Huang 等人（2020）肥皂膜论文的复现 |
| `archive/process-evidence-20260623` | 整理后的研发证据 |

## 数据与素材

- 回放数据为合成数据，另附一段 PhysioNet BIDMC 开源数据用于测试，均不是出演者本人的数据。
- 生理数据只用于艺术控制，不作医学判断。
- 配乐音轨为 CC0 素材，出处见 [`SOURCES.md`](mvp/audio/stems/SOURCES.md)；三维渲染使用 Three.js（MIT）。
