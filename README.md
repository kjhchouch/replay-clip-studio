# Replay Clip Studio · 直播回放剪辑工作台

从直播回放的语音内容中筛选候选片段，由运营人员审核后在浏览器内导出视频。适用于访谈、讲解和口播等可以通过转录文本定位内容的场景。

## 处理流程

1. 浏览器通过 FFmpeg.wasm 从本地原视频抽取单声道音频，仅将音频交给后端处理。
2. 后台 worker 领取任务，使用 Groq ASR 分段转录，将局部时间换算为整场回放的时间。
3. 分析器按上下文预算分批读取转录文本，生成候选区间、标题与摘要。程序校验区间、对齐语句边界，并按场景规则过滤重叠候选。
4. 详情页通过 SSE 显示进度，断线后回退到轮询。审核完成后，浏览器按选定区间裁切本地原片，打包为 ZIP。

## 代码入口

| 模块 | 实现 |
| --- | --- |
| [任务领取](backend/app/services/task_runner.py) | asyncio worker、数据库状态、启动恢复 |
| [处理流水线](backend/app/workers/pipeline.py) | 音频验证、转录、候选分析与结果持久化 |
| [候选分析](backend/app/services/analyzer.py) | 批次重试、时间校验、边界对齐和去重 |
| [本地视频导出](frontend/src/services/videoClipExporter.ts) | React / TypeScript、FFmpeg.wasm 和 ZIP 打包 |

## 本地启动

准备 Python 3.11+、uv、Node.js、npm、Docker 和可在 PATH 中调用的 FFmpeg / ffprobe。在项目根目录启动 PostgreSQL 并准备后端配置。

```powershell
docker compose up -d
Copy-Item backend/.env.example backend/.env
```

在 `backend/.env` 中配置数据库连接、`GROQ_API_KEY` 与 `DEEPSEEK_API_KEY`。随后分别在两个终端启动服务。

```powershell
cd backend
uv sync
uv run alembic upgrade head
uv run uvicorn app.main:app --host 127.0.0.1 --port 8001
```

```powershell
cd frontend
npm ci
npm run dev
```

打开 Vite 输出的本地地址。分析完成后，任务保存的是剪辑方案，导出 MP4 仍需要访问原视频。流复制裁切的实际起点受源视频关键帧影响。

## 许可

MIT License.

