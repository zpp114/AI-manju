# AI 漫剧创作台

输入一句故事梗概，生成最多五个分镜。你可以逐镜修改角色、场景、动作和镜头描述，再用修改后的分镜生成图片，将静帧转成视频。生成的素材保存在本地资源库中，视频片段可以调整顺序并合并导出。

## 本地运行

使用 Node.js 22.13 或更高的 22.x 版本和 npm。生成分镜、图片和视频需要有相应模型调用权限的 QNAIGC API 密钥。

在项目根目录打开 PowerShell，安装并配置后端：

```powershell
cd backend
npm ci
Copy-Item .env.example .env
```

首次配置时，在 `backend/.env` 中填写 `QNAIGC_API_KEY`，然后在同一终端运行 `npm run dev`。如需切换模型，可分别设置 `QNAIGC_MODEL`、`QNAIGC_IMAGE_MODEL` 和 `QNAIGC_VIDEO_MODEL`。

在项目根目录另开一个终端启动前端：

```powershell
cd frontend
npm ci
npm run dev
```

打开 Vite 输出的本地地址（默认 http://localhost:5173）。开发服务器会将 API 请求转发到后端，默认端口为 8787。访问 http://localhost:8787/health 可以检查后端是否启动。

## 项目结构

| 目录 | 职责 |
| --- | --- |
| frontend/ | TypeScript 和 Vite 实现的分镜编辑、素材预览与视频编排界面 |
| backend/src/llm/ | 分镜文本、图片和视频生成服务的客户端 |
| backend/src/db/ | 使用 SQLite 保存与读取本地素材 |
| backend/src/server.ts | Fastify API 和视频合并逻辑 |

前后端均可在各自目录运行 `npm run build`。项目采用 [Apache License 2.0](LICENSE)。
