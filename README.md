**中文** | [English](README.en.md)

# 正念肥皂泡 · 实时原型

影像作品《正念肥皂泡》的实时网页原型。作品里的 AI 助手不断评估你是否平静，**它越评估，平静越像压力。** 原型回放呼吸和心跳数据，用来驱动肥皂泡、配乐和语音。

[**观看最终作品 →**](https://yifanzhang.dev/soap) · 张一蕃等人创作 · 2026

![过载阶段的泡泡](docs/images/overload-stage.jpg)

> 本仓库是前两版实时原型和研发记录，默认回放合成的生理数据。最终影片改用离线物理模拟，见作品页。

## 运行

需要 Node.js，不需要安装依赖或下载模型。

```bash
git clone --depth 1 https://github.com/ifmanzhang/PerformanceData_YifanZHANG.git
cd PerformanceData_YifanZHANG
npm start
```

打开 <http://127.0.0.1:4173>，点击“开始演出”。

## 它怎样工作

生理数据回放 → 时间线与压力值 → **画面 / 配乐 / 语音**

- **画面**：在 GPU 上模拟肥皂膜的厚度和流动，再由膜厚计算彩色条纹。
- **配乐**：四条音轨随压力值混合。
- **语音**：Qwen3.5 写提示语，Qwen3-TTS 合成。默认从 99 条预生成的英文语音中随机选播。安装模型后，设置 `VOICE_MODE=live` 可改为本地实时生成，见[模型安装说明](mvp/README.md)。

演出约五分钟，分为五个阶段：安静进入、引导放松、评估、过载、结束。

![薄膜干涉色的实时渲染](docs/images/thin-film-render.jpg)

## 目录与分支

| 路径 | 内容 |
|---|---|
| `mvp/` | 可运行的应用：前端、服务端、音频和预生成语音 |
| `scripts/` | 数据预处理、语音预生成、模型安装 |
| `data/` | 测试数据及说明 |
| `docs/` | 项目方案、研发日志、证据索引 |
| `artifacts/` | 迭代截图和测试报告 |

`main` 分支是实时原型。其他主要分支：

- `codex/huang-clean-paper-reproduction`：复现 Huang 等人（2020）的肥皂膜论文
- `archive/process-evidence-20260623`：整理后的研发证据

## 数据与素材

- 默认使用合成的生理数据，仓库另附一段 PhysioNet BIDMC 公开数据用于测试。所有数据都不是出演者本人的。
- 生理数据只用于艺术控制，不作医学判断。
- 配乐音轨为 CC0 素材，见[出处](mvp/audio/stems/SOURCES.md)。三维渲染使用 Three.js（MIT）。
