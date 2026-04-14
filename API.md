# VLMac API 文档

**服务端口**: `59093`  
**Base URL**: `http://<host>:59093`

## 架构概览

双通道架构：

- **浏览器推流**（主要）：浏览器 MediaRecorder → WebSocket 二进制推流 → 服务端缓冲 → ffmpeg 提取帧 → VLM 分析
- **Headless 采集**（次要）：服务端 ffmpeg 直接从 V4L2 设备采集 → 定时 VLM 分析（无需浏览器）

浏览器推流模式下，前端 Diff Engine（16×9 网格像素对比）检测画面变化，变化事件通过 WS 实时同步到服务端，辅助帧提取和场景标注。

```
浏览器 getUserMedia → MediaRecorder
  ├── WS Binary → 服务端 video_chunks 缓冲
  ├── Diff Engine → activityEvents → WS activity_event → 服务端 server_activity_events
  ├── 手动查询: sendQuery → WS query → 消费缓冲 → VLM
  └── 定时任务: WS create_task → 服务端周期消费缓冲 → VLM（单任务模式）
```

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `VLLM_BASE_URL` | `http://localhost:58000` | vLLM 服务地址 |
| `VLLM_MODEL` | `RM-01 VLM` | vLLM 模型名称 |
| `MINIO_ENDPOINT` | `localhost:59000` | MinIO 服务地址 |
| `MINIO_ACCESS_KEY` | `rm01` | MinIO 访问密钥 |
| `MINIO_SECRET_KEY` | `rm01rm01` | MinIO 密钥 |
| `MINIO_BUCKET` | `rm01` | MinIO 存储桶 |
| `MINIO_PREFIX` | `context` | MinIO 对象前缀 |

---

## 1. WebSocket（主要接口）

### `ws://<host>:59093/ws`

双向通道，传输二进制视频流 + JSON 控制消息。

### 客户端 → 服务端

#### 二进制消息

| 内容 | 说明 |
|------|------|
| MediaRecorder chunk (bytes) | 视频流数据。WebM 格式首块须以 EBML 头 `1a45dfa3` 开头，否则丢弃 |

#### JSON 消息

| type | 字段 | 说明 |
|------|------|------|
| `set_mime` | `mime` | 设置视频 MIME（如 `video/webm`），清空视频缓冲和活动事件 |
| `query` | `text`, `system_prompt`, `id`, `scene_threshold`, `min_interval`, `activity_events: [{t, type, intensity, ratio, desc}]`, `no_history` | 手动查询：消费当前视频缓冲 → 提取帧 → VLM 流式回答 |
| `activity_event` | `event: {t, type, intensity, ratio, desc}` | Diff Engine 检测到的单个变化事件，累积供定时任务使用 |
| `clear_history` | — | 清除对话历史 + 视频缓冲 + 活动事件 |
| `reset_stream` | — | 仅清空视频缓冲 |
| `create_task` | `interval`, `prompt`, `system_prompt`, `scene_threshold`, `min_interval` | 创建 WS 定时任务（单任务模式，自动停止已有任务） |
| `start_config` | — | 从全局配置创建任务（单任务模式，自动停止已有任务） |
| `stop_all_tasks` | — | 停止所有 WS 定时任务 |
| `delete_task` | `task_id` | 删除指定 WS 定时任务 |
| `list_tasks` | — | 列出当前 WS 连接的所有定时任务 |
| `ping` | — | 心跳 |

### 服务端 → 客户端

| type | 字段 | 触发 |
|------|------|------|
| `stream_status` | `chunks`, `size_kb`, `duration` | 每次接收二进制视频块后 |
| `stream_reset` | — | 缓冲被消费或主动清空后 |
| `start` | `id`, `frames_used`, `total_extracted`, `video_duration`, `activity_events` | 手动查询开始 VLM 分析 |
| `token` | `id`, `text` | VLM 流式返回 token |
| `done` | `id` | 查询完成 |
| `error` | `id`(可选), `text` | 错误信息 |
| `history_cleared` | — | clear_history 响应 |
| `pong` | — | ping 响应 |
| `task_created` | `task_id`, `interval`, `prompt` | create_task / start_config 响应 |
| `task_deleted` | `task_id` | delete_task 响应 |
| `task_list` | `tasks: [{task_id, interval, prompt, running}]` | list_tasks 响应 |
| `task_start` | `task_id`, `id`, `frames_used`, `video_duration`, `activity_events` | 定时任务开始查询 |
| `task_result` | `task_id`, `id`, `query_count` | 定时任务查询完成 |
| `task_error` | `task_id`, `text` | 定时任务出错 |
| `all_tasks_stopped` | `stopped: [task_id, ...]` | stop_all_tasks 响应 |

---

## 2. REST API — 全局配置

### `GET /api/config`

获取全局配置。未保存时返回默认值。

```json
{
  "config": {
    "device": "",
    "interval": 30,
    "prompt": "请描述当前画面中的内容和变化。",
    "system_prompt": "",
    "scene_threshold": 0.05,
    "min_interval": 3.0,
    "resolution": "1920x1080",
    "bitrate": "500000"
  }
}
```

### `POST /api/config`

保存全局配置。支持部分更新（只传需要修改的字段）。

**请求体**（均为可选）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `device` | string | 视频设备标识 |
| `interval` | int | 查询间隔（秒） |
| `prompt` | string | 任务提示词 |
| `system_prompt` | string | 系统提示词 |
| `scene_threshold` | float | 变化灵敏度 |
| `min_interval` | float | 保底采样间隔（秒） |
| `resolution` | string | 分辨率（如 `"1920x1080"`） |
| `bitrate` | string | 视频码率（如 `"500000"`） |

**响应**：

```json
{
  "status": "saved",
  "config": { ... }
}
```

---

## 3. REST API — 设备管理

### `GET /api/devices`

列出所有可用的 UVC/V4L2 视频采集设备（用于 Headless 任务）。

```json
{
  "devices": [
    {"name": "USB Camera", "path": "/dev/video0"}
  ]
}
```

---

## 4. REST API — Headless 任务管理

> 服务端 V4L2 直接采集的后台任务，不依赖浏览器推流。需要服务器有摄像头设备。

### `GET /api/tasks`

列出所有 Headless 任务。

```json
{
  "tasks": [{
    "task_id": "abc12345",
    "running": true,
    "device": "/dev/video0",
    "resolution": "1920x1080",
    "interval": 30,
    "scene_threshold": 0.05,
    "min_interval": 3.0,
    "bitrate": "1M",
    "timer_prompt": "请描述当前画面中的内容和变化。",
    "system_prompt": "...",
    "results_count": 5,
    "query_count": 5,
    "created_at": "2026-04-14T08:00:00+00:00",
    "session_filename": "task_abc12345.md"
  }]
}
```

### `GET /api/tasks/{task_id}`

获取指定任务详情。格式同上 `tasks` 数组中的单个元素。

### `POST /api/tasks`

创建并启动 Headless 任务。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `device` | string | `""` (自动选首个设备) | V4L2 设备路径 |
| `resolution` | string | `"1920x1080"` | 采集分辨率 |
| `interval` | int | `30` | 查询间隔（秒），5–3600 |
| `scene_threshold` | float | `0.05` | 场景灵敏度，0.01–1.0 |
| `min_interval` | float | `3.0` | 保底采样间隔（秒），0.5–60.0 |
| `bitrate` | string | `"1M"` | 视频编码码率 |
| `timer_prompt` | string | `"请描述当前画面中的内容和变化。"` | 提示词 |
| `system_prompt` | string | `""` | 系统提示词 |

### `DELETE /api/tasks/{task_id}`

停止并删除任务。

### `GET /api/tasks/{task_id}/results`

获取任务结果（`?limit=10`）。

---

## 5. REST API — MinIO 存储

### `GET /api/minio/list`

列出 `context/` 下所有文件（`?limit=50`）。

```json
{
  "objects": [{
    "name": "context/context.md",
    "size": 1234,
    "last_modified": "2026-04-14T08:00:00+00:00"
  }]
}
```

### `GET /api/minio/read`

读取文件内容（`?path=context/xxx.md`）。仅允许访问 `context/` 前缀下的文件。

```json
{
  "path": "context/xxx.md",
  "content": "..."
}
```

### `GET /api/minio/stats`

存储统计信息。

```json
{
  "count": 6,
  "total_size": 29670
}
```

---

## 6. REST API — 启动 / 停止 / 状态

> 主要控制接口。无需参数，自动从全局配置读取设置并使用浏览器 WS 推流。需要 WebSocket 已连接。

### `POST /api/start`

从全局配置启动 WS 定时任务（单任务模式，自动停止已有任务）。无需请求体。

**前置条件**：浏览器已通过 WebSocket 连接并推流。

**响应**：

```json
{
  "task_id": "d5f0c9e1",
  "status": "started",
  "interval": 30,
  "prompt": "请描述当前画面中的内容和变化。"
}
```

**错误**（无 WS 连接时）：

```json
{
  "error": "No active WebSocket connection"
}
```

### `POST /api/stop`

停止当前 WS 任务。无需请求体。

**响应**：

```json
{
  "status": "stopped",
  "stopped": ["d5f0c9e1"]
}
```

### `GET /api/status`

获取当前系统状态（WS 连接、WS 任务、Headless 任务）。

```json
{
  "ws_connected": true,
  "ws_task": {
    "task_id": "d5f0c9e1",
    "interval": 30,
    "prompt": "请描述当前画面中的内容和变化。",
    "running": true
  },
  "headless_tasks_count": 0,
  "headless_running_count": 0,
  "headless_tasks": []
}
```

### `GET /api/results`

所有 Headless 任务的合并结果（`?limit=10`）。

### `GET /api/minio/stats`

存储统计（文件数、总大小）。

---

## 6. 存储文件说明

| 文件模式 | 写入方式 | 说明 |
|----------|----------|------|
| `context/context.md` | 连接时**覆盖**，查询后**追加** | 当前活跃上下文 |
| `context/session_{YYYYMMDD_HHMMSS}.md` | WS 手动查询后**追加** | 浏览器会话完整记录 |
| `context/ws_task_{task_id}.md` | WS 定时任务查询后**追加** | WS 定时任务记录 |
| `context/task_{task_id}.md` | Headless 任务查询后**追加** | Headless 任务记录 |

---

## 7. 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# 启动服务
python server.py

# 打开 WebUI（浏览器推流模式）
# 访问 http://localhost:59092

# --- 以下为 Headless 模式（需要服务器有摄像头） ---

# 查看设备
curl http://localhost:59092/api/devices

# 创建 Headless 任务
curl -X POST http://localhost:59092/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"device": "/dev/video0", "interval": 30, "timer_prompt": "描述画面变化"}'

# 查看任务结果
curl http://localhost:59092/api/tasks/abc12345/results

# 停止任务
curl -X DELETE http://localhost:59092/api/tasks/abc12345

# 读取上下文
curl "http://localhost:59092/api/minio/read?path=context/context.md"
```
