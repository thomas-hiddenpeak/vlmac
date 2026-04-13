# VLMac REST API 文档

**服务端口**: `59092`（默认）  
**Base URL**: `http://<host>:59092`

## 架构概览

统一采集架构：所有视频采集均通过服务端 ffmpeg 从 V4L2 设备采集，无需浏览器推流。
支持两种使用模式：

- **手动查询**：通过 WebSocket 发送问题 → 服务端临时采集 N 秒 → 提取帧 → VLM 流式回答
- **定时任务**：通过 REST API 创建 → 服务端周期性采集+分析，无需保持浏览器打开

多个任务共享相同设备的 CaptureManager（ffmpeg 实例）。

```
设备 /dev/video0 → CaptureManager (共享)
                     ├── Task abc123 (30s, prompt A)
                     ├── Task def456 (60s, prompt B)
                     └── WebSocket 手动查询 (临时借用)
```

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `VLLM_BASE_URL` | `http://localhost:58000` | vLLM 服务地址 |
| `VLLM_MODEL` | `RM-01 VLM` | vLLM 模型名称 |
| `MINIO_ENDPOINT` | `localhost:9000` | MinIO 服务地址 |
| `MINIO_ACCESS_KEY` | `rm01` | MinIO 访问密钥 |
| `MINIO_SECRET_KEY` | `rm01rm01` | MinIO 密钥 |
| `MINIO_BUCKET` | `rm01` | MinIO 存储桶 |
| `MINIO_PREFIX` | `context` | MinIO 对象前缀 |

---

## 1. 设备管理

### `GET /api/devices`

列出所有可用的 UVC/V4L2 视频采集设备。

**响应**:
```json
{
  "devices": [
    {"name": "USB Camera", "path": "/dev/video0"},
    {"name": "USB Camera", "path": "/dev/video1"}
  ]
}
```

---

## 2. 任务管理（多任务）

### `GET /api/tasks`

列出所有任务。

**响应**:
```json
{
  "tasks": [
    {
      "task_id": "abc12345",
      "running": true,
      "device": "/dev/video0",
      "resolution": "1920x1080",
      "interval": 30,
      "scene_threshold": 0.05,
      "min_interval": 3.0,
      "bitrate": "1M",
      "timer_prompt": "请描述当前画面中的内容和变化。",
      "system_prompt": "你是一个敏锐的视觉观察助手...",
      "results_count": 5,
      "query_count": 5,
      "created_at": "2026-04-14T08:00:00+00:00",
      "session_filename": "task_abc12345.md"
    }
  ]
}
```

### `GET /api/tasks/{task_id}`

获取指定任务详情（字段同上）。

### `POST /api/tasks`

创建并启动一个新任务。

**请求体** (JSON):

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `device` | string | `""` (自动选择首个设备) | V4L2 设备路径，如 `/dev/video0` |
| `resolution` | string | `"1920x1080"` | 采集分辨率 `WxH` |
| `interval` | int | `30` | 定时查询间隔（秒），范围 5–3600 |
| `scene_threshold` | float | `0.05` | 场景变化灵敏度（0-1，越小越敏感），范围 0.01–1.0 |
| `min_interval` | float | `3.0` | 保底采样间隔（秒），范围 0.5–60.0 |
| `bitrate` | string | `"1M"` | 视频编码码率，如 `500K`, `1M`, `2M` |
| `timer_prompt` | string | `"请描述当前画面中的内容和变化。"` | 每次查询发送的提示词 |
| `system_prompt` | string | `""` (使用内置默认) | 系统提示词 |

**成功响应**:
```json
{
  "task_id": "abc12345",
  "status": "started",
  "device": "/dev/video0",
  "resolution": "1920x1080",
  "interval": 30,
  "scene_threshold": 0.05,
  "min_interval": 3.0,
  "bitrate": "1M"
}
```

### `DELETE /api/tasks/{task_id}`

停止并删除指定任务。

**响应**:
```json
{"status": "stopped", "task_id": "abc12345"}
```

### `GET /api/tasks/{task_id}/results`

获取指定任务的查询结果。

| 参数 | 位置 | 类型 | 默认值 | 说明 |
|------|------|------|--------|------|
| `limit` | query | int | `10` | 返回最近 N 条结果 |

---

## 3. 兼容接口

旧版单任务接口保留，映射到多任务系统：

| 旧接口 | 行为 |
|--------|------|
| `GET /api/status` | 返回任务总览（运行数、任务列表摘要） |
| `POST /api/start` | 等同于 `POST /api/tasks`（创建新任务） |
| `POST /api/stop` | 停止**所有**任务 |
| `GET /api/results` | 返回所有任务的合并结果（按时间倒序） |

---

## 4. MinIO 存储

### `GET /api/minio/list`

列出 `context/` 下所有文件，按修改时间倒序。

| 参数 | 位置 | 类型 | 默认值 | 说明 |
|------|------|------|--------|------|
| `limit` | query | int | `50` | 最多返回条数 |

### `GET /api/minio/read`

读取指定文件内容（路径需以 `context/` 开头）。

| 参数 | 位置 | 类型 | 说明 |
|------|------|------|------|
| `path` | query | string (**必填**) | 对象完整路径 |

### `GET /api/minio/stats`

获取存储统计（文件数、总大小）。

---

## 5. 存储文件说明

| 文件 | 写入方式 | 说明 |
|------|----------|------|
| `context/context.md` | 任务启动时 **重写**，每次查询 **追加** | 当前活跃上下文 |
| `context/task_{task_id}.md` | 每次查询 **追加** | Headless 任务的完整查询记录 |
| `context/session_YYYYMMDD_HHMMSS.md` | 每次查询 **追加** | WebSocket 会话的查询记录 |

---

## 6. WebSocket

### `ws://<host>:59092/ws`

WebUI 使用的双向 WebSocket 通道，仅传输 JSON 消息（不再传输二进制视频流）。

**客户端 → 服务端**：
- `{type: "query", text, device, duration, scene_threshold, min_interval, resolution, bitrate, system_prompt, id}` — 发起查询，服务端自动从指定设备采集 `duration` 秒视频后分析
- `{type: "clear_history"}` — 清除对话历史
- `{type: "ping"}` — 心跳

**服务端 → 客户端**：
- `{type: "capturing", device, duration}` — 采集开始
- `{type: "start", frames_used, total_extracted, video_duration}` — VLM 分析开始
- `{type: "token", text}` — 流式回答 token
- `{type: "done"}` — 查询完成
- `{type: "error", text}` — 错误信息

---

## 7. 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# 启动服务
python server.py

# 查看设备
curl http://localhost:59092/api/devices

# 创建任务 A（30秒间隔，描述变化）
curl -X POST http://localhost:59092/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"device": "/dev/video0", "interval": 30, "timer_prompt": "描述画面变化"}'

# 创建任务 B（同一设备，60秒间隔，不同提示词）
curl -X POST http://localhost:59092/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"device": "/dev/video0", "interval": 60, "timer_prompt": "检测是否有异常情况"}'

# 查看所有任务
curl http://localhost:59092/api/tasks

# 查看某个任务的结果
curl http://localhost:59092/api/tasks/abc12345/results

# 停止某个任务
curl -X DELETE http://localhost:59092/api/tasks/abc12345

# 读取当前上下文
curl "http://localhost:59092/api/minio/read?path=context/context.md"
```
