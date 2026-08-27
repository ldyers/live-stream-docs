# 水晶直播间 AI 无人直播系统 — 总览

> 一套跑在单台 Windows 直播机上的完整 AI 无人直播流水线：观众弹幕 → 知识检索 + 大模型生成口播 → 本地 TTS 合成 → 自动播报进直播间，附带画面实时去重、弹幕切场景、服务统一管控。

## 系统架构

```
                        ┌─────────────────────────────────────────────┐
                        │              淘宝直播间 (tbzb)                │
                        └──────────────────┬──────────────────────────┘
                                           │ mtop轮询 (Playwright凭证)
                  ┌────────────────────────▼────────────────────────┐
                  │        tb-live 弹幕桥 (:23461)  [ldyers/tb-live] │
                  │   chat/write → 写FlyAiLive兼容日志行             │
                  └────────────────────────┬────────────────────────┘
      FlyAiLive(抖音源) ────写日志文件──────┤
                                           ▼
                  ┌─────────────────────────────────────────────────┐
                  │      live-brain 中枢 (:23460) [ldyers/live-brain]│
                  │  增量tail→过滤/冷却→┌RAG(LightRAG :9621)          │
                  │                    ├LLM主备(GMI双模型,429回队)    │
                  │                    ▼                            │
                  │       VSA Bert-VITS2 (:23456) 流式TTS            │
                  │       ↓ 频域EQ对齐视频原声 + 峰值归一化            │
                  │       winmm声卡播放(句间随机停顿)                 │
                  └───────┬──────────────────────┬──────────────────┘
                          │ obs-websocket v5     │
              播报时Ducking静音10个VLC源          弹幕关键词切场景(11场景)
                          ▼                      ▼
        ┌───────────────────────────────────────────────────────────┐
        │ video-dedup-live (:7862) [ldyers/video-dedup-live]         │
        │ OBS GPU滤镜参数持续漂移: 色彩±0.03/hue±4°/锐化/裁剪0~4px    │
        │ 零延迟零转码, 每秒lerp15%, 每帧指纹不同 → 平台查重失效       │
        └────────────────────────┬──────────────────────────────────┘
                                 ▼
                        OBS Studio 推流 → 直播间
        
        ┌───────────────────────────────────────────────────────────┐
        │ live-control-panel (:9000) [ldyers/live-control-panel]     │
        │ FastAPI面板: 全部13类服务一键启停/守护/状态/frp隧道          │
        └───────────────────────────────────────────────────────────┘
```

## 组件仓库

| 仓库 | 角色 | 技术 |
|---|---|---|
| **[ldyers/live-brain](https://github.com/ldyers/live-brain)** | 弹幕AI回复中枢（最核心） | 纯Python标准库单文件1600行 |
| **[ldyers/tb-live](https://github.com/ldyers/tb-live)** | 淘宝弹幕获取桥 | Playwright + mtop协议 |
| **[ldyers/video-dedup-live](https://github.com/ldyers/video-dedup-live)** | 画面实时去重 | obs-websocket v5 GPU滤镜 |
| **[ldyers/live-control-panel](https://github.com/ldyers/live-control-panel)** | 服务统一控制面板 | FastAPI + services.yaml热重载 |

## 引用的开源项目（不在此仓库，需单独部署）

| 项目 | 在系统中的角色 | 地址 |
|---|---|---|
| **VSA** (Bert-VITS2 封装) | TTS 语音合成服务 :23456 | https://github.com/fishaudio/Bert-VITS2 (底模 CC-BY-NC-SA, 商用需评估) |
| **LightRAG** | 知识图谱 RAG :9621 | https://github.com/HKUDS/LightRAG |
| **OBS Studio** | 推流/场景/Ducking执行器 | https://github.com/obsproject/obs-studio |
| **TaobaoLiveWebFetcher** | tb-live 的 mtop 协议参考 | https://github.com/ztj7728/TaobaoLiveWebFetcher |
| **VB-Audio Cable** | 虚拟声卡(TTS进OBS的通路) | https://vb-audio.com/Cable/ |

## 性能实测（2026-08-27 生产环境）

| 环节 | 耗时 |
|---|---|
| RAG 检索 (only_need_context) | **0.3s**（熔断保护, 最差3s） |
| LLM 主备（DeepSeek-V4-Flash / gemini-flash-lite） | **2.7~5.3s**（429自动切换） |
| TTS 合成+EQ后处理 | 6~10s（视句长） |
| 端到端 弹幕→开口 | **~7s**（优化前22.5s） |
| 高峰期丢弹幕 | **0**（回队兜底机制） |

## 音频一致性工程（视频原声 vs TTS）

采样 VLC 源视频音频与 TTS 输出对比分析后落地：

| 指标 | 视频原声 | TTS调前 | TTS调后 |
|---|---|---|---|
| 语速(音节/s) | 2.46 | 3.25(+32%) | **2.62**（tts_speed=80） |
| 低频浑浊(80-250Hz占比) | 12.4% | 29.5% | **16.9%**（110Hz高通） |
| 清晰度区(2-4kHz占比) | ~3% | 0.9% | **2.7%**（2.8kHz+4.5dB峰值） |

参数已固化在 live-brain `_apply_eq()` 与默认 config。

## 快速部署（一台 Windows 直播机）

1. 装 OBS Studio + obs-websocket 插件(开4455) + VB-Audio Cable
2. 部署 [VSA](https://github.com/fishaudio/Bert-VITS2):23456 与 [LightRAG](https://github.com/HKUDS/LightRAG):9621
3. 克隆四个本系仓库, 按各自 README 配置端口互连
4. `live-control-panel` 里 `services.yaml` 改成你的路径, `python main.py` 打开 :9000 统一管理
5. live-brain WebUI(:23460) 填 LLM base_url/key/model, 上传知识库文档到 LightRAG

## License

各模块仓库代码均为 MIT。引用的第三方项目各有自己的许可（见上表），其中 Bert-VITS2 底模**禁止商用**——商用场景请自行更换商用友好的 TTS 底模或获得授权。
