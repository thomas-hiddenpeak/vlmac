# Project Guidelines

## Overview

VLMac — 实时视频流 → 视觉语言模型(VLM)分析平台。浏览器采集视频通过 WebSocket 推流至 FastAPI 后端，ffmpeg 提取关键帧后交由 vLLM 推理，结果存入 MinIO。

## Architecture

**单文件后端** (`server.py` ~1500行) + **单页前端** (`static/index.html` ~1650行)，无构建步骤。

核心组件边界：
- **WebSocket 双通道** (`/ws`)：接收二进制视频块 + JSON 控制消息（query / activity_event / create_task 等）
- **帧提取引擎** (`extract_frames_from_bytes`)：事件驱动优先帧选择 + 场景检测 + 智能降采样（≤50帧硬限）
- **VLM 交互** (`stream_vlm_response`)：流式 OpenAI 兼容 API 调用，支持多轮对话（≤20轮）
- **定时任务系统**：WS 单任务模式（共享浏览器流，新任务自动替换旧任务）与 Headless 任务（独占 V4L2 设备）两类
- **全局配置** (`config.json`)：保存/加载所有 WebUI 设置（设备、分辨率、码率、提示词、灵敏度等）
- **MinIO 存储**：自动持久化分析结果为 Markdown，按 session/task 隔离

**前端 Diff Engine**：16×9 网格 500ms 对比检测画面变化，分 5 级推送事件到服务端。

详细协议与端点见 [API.md](../API.md)。

## Build and Test

```bash
# 安装依赖
pip install -r requirements.txt

# 系统依赖（必须）
# ffmpeg, ffprobe — 帧提取
# v4l2-ctl — Linux 视频设备枚举（Headless 任务需要）

# 启动（默认 0.0.0.0:59093）
python server.py

# 外部服务（需独立启动）
# vLLM 服务: 默认 http://localhost:58000  (env: VLLM_BASE_URL)
# MinIO:     默认 localhost:59000          (env: MINIO_ENDPOINT)
```

无正式测试框架。手动验证时访问 `http://localhost:59093`。

## Conventions

- **语言**：代码注释和用户面文案使用中文，变量名和函数名使用英文
- **单文件架构**：后端逻辑全部在 `server.py`，前端全部在 `static/index.html`，不拆分模块
- **WebSocket 消息协议**：所有控制消息为 JSON（带 `type` 字段），视频数据为二进制；协议细节见 [API.md](../API.md)
- **WebM 首块校验**：必须以 EBML 头 `0x1a45dfa3` 开头，否则丢弃
- **环境变量配置**：所有外部服务地址通过环境变量配置（`VLLM_BASE_URL`, `VLLM_MODEL`, `MINIO_*`），默认值硬编码在 `server.py` 顶部
- **MinIO 文件命名**：`context/context.md`（活跃上下文）、`context/session_{timestamp}.md`、`context/ws_task_{id}.md`、`context/task_{id}.md`

## Key Pitfalls

- `query_lock` 互斥锁防止并发查询 — 前一个查询未完成时新请求会返回错误
- 查询/清除历史后 video_chunks 清空并重启 MediaRecorder，通过 generation 编号避免过期数据混入
- Headless `CaptureManager` 使用引用计数，最后一个任务删除时才释放设备
- vLLM 调用超时 120s；帧提取为 CPU 密集操作
- 降采样时无 activity_events 则退化为周期采样（帧内容可能相似）
