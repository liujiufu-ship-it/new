# CyberStudio — 后端完整方案

> 版本：v1.1 · 日期：2026-04  
> 适用：CyberStudio（tapnow.ai 复刻）React 19 + TypeScript SPA 配套后端

---

## 阶段说明

本项目分两个阶段推进，**当前处于第一阶段**：

| 阶段 | 状态 | 存储方式 | 说明 |
|------|------|---------|------|
| **① 本地服务阶段（当前）** | ✅ 进行中 | 本机磁盘 + SQLite + 内存 | 无需云服务，零成本启动，快速验证功能 |
| **② 生产部署阶段（规划）** | 🔲 待启动 | PostgreSQL + Redis + OSS | 多用户、高可用，按需切换 |

**当前各模块实际存储位置：**

| 数据类型 | 第一阶段（当前）| 第二阶段（规划）|
|---------|--------------|--------------|
| 用户信息 / 认证 | SQLite 本地文件 | PostgreSQL `users` 表 |
| 画布数据（节点/连线）| SQLite 本地文件 | PostgreSQL `canvases` 表 |
| 上传图片 / 视频 / 音频 | 本机磁盘 `uploads/` 目录 | MinIO / 阿里云 OSS |
| AI 生成图片 | 本机磁盘 `generated/` 目录 | OSS + `ai_tasks` 表 |
| 提示词模板 | SQLite 本地文件 | PostgreSQL `prompt_templates` 表 |
| Session / Token | SQLite 本地文件 | Redis + HttpOnly Cookie |
| 任务进度 | 内存 `Map` + SSE | Redis + BullMQ |

---

## 目录

1. [整体架构](#1-整体架构)
2. [用户认证与授权](#2-用户认证与授权)
3. [数据库与文件存储](#3-数据库与文件存储)
4. [API 接入层](#4-api-接入层)
5. [任务队列](#5-任务队列)
6. [提示词管理（Prompt 配置中心）](#6-提示词管理prompt-配置中心)
7. [数据安全](#7-数据安全)
8. [服务健康检查](#8-服务健康检查)
9. [本地启动指南](#9-本地启动指南)
10. [第二阶段迁移路线图](#10-第二阶段迁移路线图)

---

## 1. 整体架构

### 1.1 第一阶段（当前 · 本地服务）

```
┌─────────────────────────────────────────────────────────┐
│                     客户端（SPA）                         │
│   React 19 · Canvas · ImageEditor · Workspace           │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP（localhost）
                         ▼
┌─────────────────────────────────────────────────────────┐
│              本地 API Server（Fastify）:3001              │
│   认证 · 画布 · 资产 · AI代理 · 提示词 · 健康检查          │
└───────────────┬─────────────────────┬───────────────────┘
                │                     │
                ▼                     ▼
┌──────────────────────┐  ┌──────────────────────────────┐
│  SQLite（本地文件）   │  │  本机磁盘文件系统              │
│  cyberstudio.db      │  │  ./data/uploads/             │
│  - users             │  │  ./data/generated/           │
│  - canvases          │  │  ./data/thumbnails/          │
│  - assets            │  │  ./data/exports/             │
│  - ai_tasks          │  └──────────────────────────────┘
│  - prompt_templates  │
│  - sessions          │
└──────────────────────┘
```

### 1.2 技术选型（第一阶段）

| 层级 | 技术 | 说明 |
|------|------|------|
| 运行时 | Node.js 22 LTS | 与前端同语言生态 |
| 框架 | Fastify 5 | 高性能，TypeScript 原生 |
| ORM | Prisma 6 + SQLite | 零配置，本地文件数据库 |
| 文件存储 | 本机磁盘 `./data/` | 直接读写，无需对象存储服务 |
| 任务队列 | 内存队列（`p-queue`）| 无需 Redis，进程内调度 |
| 认证 | JWT（HS256）| 本地密钥，单机使用 |
| 提示词 | SQLite 表 + 内存缓存 | 热更新，无需 Redis |
| 监控 | 本地日志文件（`pino`）| 滚动写入 `./logs/` |

---

## 2. 用户认证与授权

### 2.1 认证方案

```
①  网易邮箱账号  ──┐
②  网易手机账号  ──┤──→  本地 Auth 路由  ──→  JWT(HS256)  ──→  业务接口
③  网易员工 OpenID ┘
```

> **第一阶段简化**：手机验证码通过控制台打印（`console.log`），不真实发短信；  
> OIDC 回调仍需网易 IdP，可选择跳过，改用邮箱登录开发调试。

### 2.2 JWT 规范（HS256 本地密钥）

```jsonc
// Header
{ "alg": "HS256", "typ": "JWT" }

// Payload
{
  "sub":   "usr_xxxxxxxxxxxxxxxx",   // 用户 ID（ULID）
  "email": "user@163.com",
  "role":  "user" | "admin",
  "plan":  "free" | "pro",
  "iat":   1700000000,
  "exp":   1700086400                // Access Token 24h
}
```

- **Access Token**：`Authorization: Bearer <token>`，有效期 24h
- **Refresh Token**：存入 SQLite `sessions` 表，有效期 30d
- **本地密钥**：`JWT_SECRET` 环境变量（开发环境写入 `.env.local`）

### 2.3 邮箱登录流程

```
POST /auth/login/email
Body: { email, password }

1. 查询 SQLite users 表 → bcrypt 验证密码（rounds=10）
2. 生成 Access Token + Refresh Token
3. Refresh Token 写入 SQLite sessions 表（TTL 30d）
4. 返回 { accessToken, user: { id, email, displayName, plan } }
```

### 2.4 手机登录流程

```
POST /auth/sms/send
Body: { phone }
→ 生成 6 位 OTP，写入 SQLite sessions 表（TTL 5min）
→ 【第一阶段】直接 console.log 打印验证码，不发真实短信

POST /auth/login/phone
Body: { phone, code }
→ 查询 SQLite 中的 OTP → 验证通过 → 颁发 Token
```

### 2.5 网易员工 OpenID（OIDC）

```
① 前端跳转：
   https://open.netease.com/oauth2/authorize
     ?response_type=code&client_id={CLIENT_ID}
     &redirect_uri={REDIRECT_URI}&scope=openid+profile+email&state={state}

② 回调：GET /auth/callback/netease?code=xxx&state=xxx

③ 服务端：
   1. 验证 state（SQLite sessions 表）
   2. POST open.netease.com/oauth2/token 换取 id_token
   3. 验证签名 → 提取 sub / email / name
   4. Upsert SQLite users 表
   5. 颁发系统 JWT → 重定向前端
```

### 2.6 Token 刷新与登出

```
POST /auth/refresh
Body: { refreshToken }
→ 查 SQLite sessions 表验证有效性
→ 颁发新 Access Token

POST /auth/logout
Body: { refreshToken }
→ 从 SQLite sessions 表删除记录
```

### 2.7 权限控制（RBAC）

| 角色 | 权限 |
|------|------|
| `guest` | 仅浏览公开内容 |
| `user` | 创建画布、生成图片 |
| `admin` | 管理提示词、查看所有数据 |

```typescript
// server/src/plugins/auth.ts
fastify.addHook("preHandler", async (request, reply) => {
  const token = request.headers.authorization?.split(" ")[1];
  if (!token) return reply.code(401).send({ code: 401, message: "未登录" });
  try {
    request.user = fastify.jwt.verify(token); // HS256 本地验证
  } catch {
    return reply.code(401).send({ code: 401, message: "Token 无效或已过期" });
  }
});
```

---

## 3. 数据库与文件存储

### 3.1 SQLite 表结构（Prisma Schema）

```prisma
// prisma/schema.prisma
datasource db {
  provider = "sqlite"
  url      = "file:./data/cyberstudio.db"
}

model User {
  id            String   @id @default(cuid())
  email         String?  @unique
  phone         String?  @unique
  passwordHash  String?
  displayName   String   @default("")
  avatarUrl     String?
  role          String   @default("user")
  plan          String   @default("free")
  oidcProvider  String?
  oidcSub       String?
  emailVerified Boolean  @default(false)
  isBanned      Boolean  @default(false)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  canvases  Canvas[]
  assets    Asset[]
  tasks     AiTask[]
  sessions  Session[]
  credits   Credit[]
}

model Session {
  id        String   @id @default(cuid())
  userId    String
  token     String   @unique
  type      String   // "refresh" | "otp" | "oidc_state"
  expiresAt DateTime
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Canvas {
  id        String   @id @default(cuid())
  userId    String
  title     String   @default("未命名画布")
  thumbnail String?  // 本地文件路径或 base64
  data      String   @default("{}")  // JSON 字符串
  isPublic  Boolean  @default(false)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  assets    Asset[]
}

model Asset {
  id        String   @id @default(cuid())
  userId    String
  canvasId  String?
  type      String   // "image" | "video" | "audio"
  filename  String
  localPath String   // 本机磁盘路径，如 ./data/uploads/usr_xxx/2026/04/abc.webp
  url       String   // 本地服务访问 URL，如 http://localhost:3001/files/uploads/...
  size      Int      @default(0)
  width     Int?
  height    Int?
  duration  Float?
  meta      String   @default("{}")
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  canvas    Canvas?  @relation(fields: [canvasId], references: [id], onDelete: SetNull)
}

model AiTask {
  id          String   @id @default(cuid())
  userId      String
  type        String   // "image_gen" | "video_gen" | "audio_gen" | "text_gen"
  model       String
  prompt      String?
  params      String   @default("{}")
  status      String   @default("pending") // pending|processing|done|failed
  resultPaths String   @default("[]")      // 本地文件路径数组 JSON
  resultUrls  String   @default("[]")      // 本地访问 URL 数组 JSON
  error       String?
  startedAt   DateTime?
  finishedAt  DateTime?
  createdAt   DateTime @default(now())
  user        User     @relation(fields: [userId], references: [id])
}

model PromptTemplate {
  id        String   @id @default(cuid())
  key       String   @unique  // 如 "image.generate.system"
  scene     String            // "image" | "video" | "audio" | "text"
  name      String
  content   String            // 支持 {{variable}} 占位符
  variables String   @default("[]")  // 变量声明 JSON
  version   Int      @default(1)
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  versions  PromptTemplateVersion[]
}

model PromptTemplateVersion {
  id         Int      @id @default(autoincrement())
  templateId String
  version    Int
  content    String
  variables  String   @default("[]")
  changedAt  DateTime @default(now())
  template   PromptTemplate @relation(fields: [templateId], references: [id])
}

model Credit {
  id        Int      @id @default(autoincrement())
  userId    String
  delta     Int
  balance   Int
  reason    String
  refId     String?
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id])
}
```

### 3.2 本地文件存储结构

```
./data/                         ← 根目录（加入 .gitignore）
├── cyberstudio.db              ← SQLite 数据库文件
├── uploads/                    ← 用户上传原文件
│   └── {userId}/{year}/{month}/{assetId}.{ext}
├── generated/                  ← AI 生成结果
│   └── {userId}/{taskId}/{index}.webp
├── thumbnails/                 ← 画布缩略图
│   └── canvas/{canvasId}.webp
├── avatars/                    ← 用户头像
│   └── {userId}.webp
└── exports/                    ← 导出文件（PSD/PNG/MP4）
    └── {userId}/{exportId}.{ext}
```

**静态文件服务**：Fastify `@fastify/static` 插件直接伺服 `./data/` 目录：

```typescript
// 文件访问 URL 格式
http://localhost:3001/files/uploads/{userId}/2026/04/{assetId}.webp
http://localhost:3001/files/generated/{userId}/{taskId}/0.webp
```

### 3.3 内存缓存（提示词热更新）

无 Redis，用 Node.js 内存 `Map` 实现提示词缓存：

```typescript
// server/src/cache/promptCache.ts
const cache = new Map<string, { content: string; cachedAt: number }>();
const TTL_MS = 5 * 60 * 1000; // 5min

export async function getPrompt(key: string): Promise<string | null> {
  const hit = cache.get(key);
  if (hit && Date.now() - hit.cachedAt < TTL_MS) return hit.content;
  // 未命中 → 查 SQLite
  const tpl = await db.promptTemplate.findUnique({ where: { key, isActive: true } });
  if (!tpl) return null;
  cache.set(key, { content: tpl.content, cachedAt: Date.now() });
  return tpl.content;
}

export function invalidatePrompt(key: string) {
  cache.delete(key); // 管理后台修改后调用，立即热更新
}
```

---

## 4. API 接入层

### 4.1 路由总览

```
/auth
  POST  /login/email            邮箱登录
  POST  /login/phone            手机登录
  POST  /sms/send               发送（打印）验证码
  GET   /callback/netease       OIDC 回调
  POST  /refresh                刷新 Token
  POST  /logout                 登出

/api/v1/users
  GET   /me                     当前用户信息
  PUT   /me                     更新昵称/头像
  GET   /me/credits             积分余额

/api/v1/canvases
  GET   /                       画布列表（分页）
  POST  /                       创建新画布
  GET   /:id                    获取画布数据
  PUT   /:id                    保存画布数据
  DELETE /:id                   删除画布
  POST  /:id/duplicate          复制画布

/api/v1/assets
  GET   /                       资产列表
  POST  /upload                 直接上传文件到本地磁盘（multipart）
  DELETE /:id                   删除资产（同步删除磁盘文件）

/api/v1/ai
  POST  /image/generate         提交图片生成任务
  POST  /image/upload           图片上传至 DreamMaker（代理）
  POST  /video/generate         提交视频生成任务
  POST  /audio/generate         提交音频生成任务
  POST  /text/generate          文本生成（直接返回）
  GET   /tasks                  任务列表
  GET   /tasks/:id              任务详情
  GET   /tasks/:id/progress     SSE 实时进度（内存 EventEmitter）

/admin/prompts                  提示词管理（role=admin）
  GET   /                       列出所有模板
  GET   /:key                   查看详情（含版本历史）
  PUT   /:key                   更新内容（自动写版本、清内存缓存）
  POST  /:key/rollback          回滚到指定版本
  POST  /:key/test              测试渲染（填入变量，返回渲染结果）

/files/*                        静态文件服务（本地磁盘）

/health                         服务健康检查
```

### 4.2 文件上传（本地磁盘直存）

```typescript
// POST /api/v1/assets/upload（multipart/form-data）
fastify.post("/api/v1/assets/upload", async (request, reply) => {
  const data = await request.file();

  // 1. 类型 & 大小校验
  const allowedTypes = ["image/jpeg","image/png","image/webp","image/gif","video/mp4","audio/mp3","audio/wav"];
  if (!allowedTypes.includes(data.mimetype)) throw new Error("不支持的文件类型");
  if (data.file.readableLength > 500 * 1024 * 1024) throw new Error("文件超过大小限制");

  // 2. 生成本地路径
  const userId = request.user.sub;
  const ext    = mime.extension(data.mimetype);
  const assetId = cuid();
  const relPath = `uploads/${userId}/${dayjs().format("YYYY/MM")}/${assetId}.${ext}`;
  const absPath = path.join(DATA_DIR, relPath);

  // 3. 写入磁盘
  await fs.mkdir(path.dirname(absPath), { recursive: true });
  await pipeline(data.file, fs.createWriteStream(absPath));

  // 4. 写入 SQLite
  const asset = await db.asset.create({
    data: {
      userId, type: data.mimetype.split("/")[0],
      filename: data.filename, localPath: relPath,
      url: `http://localhost:${PORT}/files/${relPath}`,
      size: (await fs.stat(absPath)).size,
    }
  });

  return { code: 0, data: asset };
});
```

### 4.3 AI 任务（内存队列 + SSE 进度）

```typescript
import PQueue from "p-queue";
import EventEmitter from "node:events";

// 图片生成队列（并发 2）
const imageQueue = new PQueue({ concurrency: 2 });
// 进度事件总线
const progressBus = new EventEmitter();

// POST /api/v1/ai/image/generate
fastify.post("/api/v1/ai/image/generate", async (request, reply) => {
  const { sceneKey, userInput, params } = request.body;
  const userId = request.user.sub;

  // 写入 SQLite（pending）
  const task = await db.aiTask.create({ data: { userId, type: "image_gen", model: params.model, status: "pending", params: JSON.stringify(params) } });

  // 推入内存队列
  imageQueue.add(async () => {
    await db.aiTask.update({ where: { id: task.id }, data: { status: "processing", startedAt: new Date() } });
    progressBus.emit(task.id, { step: 1, total: 4, message: "连接生成服务..." });

    try {
      // 从 SQLite/内存缓存获取提示词模板
      const systemPrompt = await getPromptRendered(`${sceneKey}.system`, params);
      const fullPrompt   = `${systemPrompt}\n\n用户需求：${userInput}`;

      const urls = await callDreamMakerAPI({ ...params, prompt: fullPrompt },
        (p) => progressBus.emit(task.id, p)
      );

      // 结果保存到本地磁盘
      const savedPaths = await downloadAndSave(urls, userId, task.id);

      await db.aiTask.update({ where: { id: task.id }, data: {
        status: "done",
        resultUrls: JSON.stringify(savedPaths.map(p => toLocalUrl(p))),
        finishedAt: new Date(),
      }});
      progressBus.emit(task.id, { done: true, status: "done", urls: savedPaths.map(toLocalUrl) });
    } catch (err) {
      await db.aiTask.update({ where: { id: task.id }, data: { status: "failed", error: String(err), finishedAt: new Date() } });
      progressBus.emit(task.id, { done: true, status: "failed", error: String(err) });
    }
  });

  return { code: 0, data: { taskId: task.id } };
});

// GET /api/v1/ai/tasks/:id/progress（SSE）
fastify.get("/api/v1/ai/tasks/:id/progress", async (request, reply) => {
  reply.raw.setHeader("Content-Type", "text/event-stream");
  reply.raw.setHeader("Cache-Control", "no-cache");
  reply.raw.setHeader("Connection", "keep-alive");

  const { id } = request.params as { id: string };
  const send = (data: object) => reply.raw.write(`data: ${JSON.stringify(data)}\n\n`);

  progressBus.on(id, send);
  request.raw.on("close", () => progressBus.off(id, send));
});
```

### 4.4 限流（内存计数器）

```typescript
// 无 Redis，用内存 Map 实现简单限流
const rateMap = new Map<string, { count: number; resetAt: number }>();

function checkRate(key: string, max: number, windowMs: number): boolean {
  const now = Date.now();
  const entry = rateMap.get(key);
  if (!entry || now > entry.resetAt) {
    rateMap.set(key, { count: 1, resetAt: now + windowMs });
    return true;
  }
  if (entry.count >= max) return false;
  entry.count++;
  return true;
}
```

---

## 5. 任务队列

### 5.1 队列设计（内存，`p-queue`）

```typescript
import PQueue from "p-queue";

const queues = {
  image: new PQueue({ concurrency: 2 }),  // 图片生成
  video: new PQueue({ concurrency: 1 }),  // 视频生成（最耗资源）
  audio: new PQueue({ concurrency: 2 }),  // 音频生成
  export: new PQueue({ concurrency: 1 }), // 文件导出
};
```

### 5.2 任务配置

| 队列 | 并发数 | 超时 | 说明 |
|------|--------|------|------|
| `image` | 2 | 120s | DreamMaker 图片生成 |
| `video` | 1 | 600s | 视频生成耗时较长 |
| `audio` | 2 | 120s | 音频生成 |
| `export` | 1 | 300s | PSD / 大图导出 |

> **注意**：内存队列在进程重启后会丢失 `pending` 状态任务。  
> 服务启动时会扫描 SQLite 中 `status='pending'` 的任务并重新入队。

```typescript
// server/src/startup.ts — 服务启动时恢复任务
async function recoverPendingTasks() {
  const pending = await db.aiTask.findMany({ where: { status: { in: ["pending", "processing"] } } });
  for (const task of pending) {
    await db.aiTask.update({ where: { id: task.id }, data: { status: "pending" } });
    queues[task.type.split("_")[0]]?.add(() => processTask(task));
  }
  console.log(`恢复了 ${pending.length} 个未完成任务`);
}
```

---

## 6. 提示词管理（Prompt 配置中心）

### 6.1 设计目标

| 目标 | 说明 |
|------|------|
| **中心化存储** | 提示词存 SQLite，不硬编码在前端 |
| **热更新** | 修改后清内存缓存，下次请求立即生效，无需重启 |
| **安全性** | 提示词仅在服务端使用，API 响应不含 prompt 原文 |
| **接口封装** | 前端只传 `sceneKey` + 用户输入，服务端组装完整 Prompt |
| **版本管理** | 每次修改写入历史版本表，支持回滚 |

### 6.2 数据流

```
管理后台 PUT /admin/prompts/:key
    │
    ├─→ 更新 SQLite prompt_templates 表
    ├─→ 写入 prompt_template_versions 版本历史
    └─→ 调用 invalidatePrompt(key) 清内存缓存
                          │
                          ▼（下次 AI 请求时）
              getPrompt(key) → 内存未命中 → 查 SQLite → 写回内存缓存
```

### 6.3 接口封装原则

```typescript
// ✅ 前端请求（干净，无 prompt）
POST /api/v1/ai/image/generate
{
  "sceneKey": "image.generate",
  "userInput": "一只在星空下奔跑的狐狸",
  "params": { "aspectRatio": "16:9", "imageSize": "2K", "n": 2, "model": "banana2" }
}

// ✅ 服务端组装（提示词不出服务端）
const systemPrompt = await getPromptRendered("image.generate.system", params);
const fullPrompt   = `${systemPrompt}\n\n用户需求：${userInput}`;
const urls = await callDreamMakerAPI({ prompt: fullPrompt, ...params });

// ✅ 返回给前端（只有结果）
{ "code": 0, "data": { "taskId": "...", "urls": [...] } }
```

### 6.4 管理接口（Admin Only）

```
GET    /admin/prompts              列出所有模板
GET    /admin/prompts/:key         查看详情 + 版本历史
PUT    /admin/prompts/:key         更新内容（自动版本化 + 清缓存）
POST   /admin/prompts/:key/rollback  回滚到指定版本
POST   /admin/prompts/:key/test    测试渲染（填入变量，返回渲染结果）
```

### 6.5 初始提示词种子数据

```typescript
// server/src/db/seed.ts
const seeds = [
  {
    key: "image.generate.system",
    scene: "image", name: "图片生成系统提示词",
    content: "你是专业图像描述专家。将用户需求转为适合 AI 绘图的英文提示词。风格：{{style}}，比例：{{aspectRatio}}。要求：构图饱满，细节丰富，光影自然。",
    variables: JSON.stringify(["style", "aspectRatio"]),
  },
  {
    key: "text.expand.system",
    scene: "text", name: "文本扩写系统提示词",
    content: "你是创意写作助手。将用户的简短描述扩展为详细、生动的文字内容，保持原有风格和语调。",
    variables: JSON.stringify([]),
  },
  {
    key: "audio.tts.system",
    scene: "audio", name: "语音合成提示词",
    content: "将以下文字转换为自然流畅的语音，语速适中，情感自然。",
    variables: JSON.stringify([]),
  },
  {
    key: "video.generate.system",
    scene: "video", name: "视频生成提示词",
    content: "根据用户描述生成视频提示词，重点描述动态效果、镜头运动和场景变化。",
    variables: JSON.stringify([]),
  },
];
```

---

## 7. 数据安全

### 7.1 传输安全

- 第一阶段：HTTP（localhost），无需 TLS
- 第二阶段迁移时：全站强制 HTTPS（TLS 1.2+）

### 7.2 密码安全

```typescript
import bcrypt from "bcrypt";
const ROUNDS = 10; // 本地开发用 10，生产用 12
const hash  = await bcrypt.hash(password, ROUNDS);
const valid = await bcrypt.compare(password, hash);
```

### 7.3 文件上传安全

- **类型白名单**：`image/jpeg`、`image/png`、`image/webp`、`video/mp4`、`audio/mp3` 等
- **大小限制**：图片 20MB，视频 500MB，音频 50MB
- **路径安全**：文件名统一替换为 `cuid()`，防止路径穿越

### 7.4 SQL 注入防护

- 全程使用 **Prisma ORM 参数化查询**，禁止拼接 SQL

### 7.5 Prompt 注入防护

```typescript
// 用户输入拼入 prompt 前，过滤特殊控制符
function sanitizeUserInput(input: string): string {
  return input
    .replace(/\{\{/g, "{ {")   // 防止注入模板变量
    .replace(/\}\}/g, "} }")
    .slice(0, 2000);            // 限制最大长度
}
```

### 7.6 API Key 管理

```bash
# .env.local（加入 .gitignore，不提交到仓库）
JWT_SECRET=your_local_secret_key_change_in_production
DREAMMAKER_API_KEY=
APIMART_KEY=
NETEASE_OIDC_CLIENT_ID=
NETEASE_OIDC_CLIENT_SECRET=
```

---

## 8. 服务健康检查

### 8.1 健康检查端点

```typescript
// GET /health（无需认证）
{
  "status": "ok",
  "timestamp": "2026-04-14T10:00:00Z",
  "version": "1.1.0",
  "uptime": 3600,
  "mode": "local"         // 标识当前为本地服务模式
}

// GET /health/ready（检查各依赖）
{
  "status": "ready",
  "checks": {
    "database":  { "status": "ok", "latency": 2, "path": "./data/cyberstudio.db" },
    "storage":   { "status": "ok", "freeGB": 45.2 },
    "queue":     { "status": "ok", "image": 0, "video": 0 },
    "prompts":   { "status": "ok", "cached": 4, "total": 4 }
  }
}
```

**实现：**

```typescript
fastify.get("/health/ready", async (request, reply) => {
  const checks: Record<string, object> = {};
  let allOk = true;

  // SQLite
  try {
    const t = Date.now();
    await db.$queryRaw`SELECT 1`;
    checks.database = { status: "ok", latency: Date.now() - t, path: DB_PATH };
  } catch (e) {
    checks.database = { status: "error", message: String(e) };
    allOk = false;
  }

  // 磁盘空间
  try {
    const stat = await fs.statfs(DATA_DIR);
    const freeGB = (stat.bfree * stat.bsize / 1024 ** 3).toFixed(1);
    checks.storage = { status: Number(freeGB) > 1 ? "ok" : "warning", freeGB: Number(freeGB), path: DATA_DIR };
  } catch (e) {
    checks.storage = { status: "error", message: String(e) };
  }

  // 内存队列
  checks.queue = {
    status: "ok",
    image: queues.image.size, video: queues.video.size,
    audio: queues.audio.size, export: queues.export.size,
  };

  return reply.code(allOk ? 200 : 503).send({ status: allOk ? "ready" : "not_ready", checks });
});
```

### 8.2 日志（Pino）

```typescript
// 滚动写入本地文件，无需 ELK/Grafana
import pino from "pino";
const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",
  transport: {
    targets: [
      { target: "pino-pretty", options: { colorize: true } },              // 控制台彩色输出
      { target: "pino/file", options: { destination: "./logs/app.log" } }, // 文件持久化
    ]
  }
});
```

---

## 9. 本地启动指南

### 9.1 环境变量（`.env.local`）

```bash
# 应用
NODE_ENV=development
PORT=3001
APP_VERSION=1.1.0

# 数据存储
DATA_DIR=./data           # 文件存储根目录
DB_PATH=./data/cyberstudio.db

# JWT（本地密钥，生产环境必须换）
JWT_SECRET=cyberstudio_dev_secret_2026

# DreamMaker AI
DREAMMAKER_API_KEY=
DREAMMAKER_API_BASE=https://api.dreammaker.netease.com

# 文本生成（apimart.ai）
APIMART_KEY=

# 网易 OIDC（可选，开发阶段可跳过）
NETEASE_OIDC_CLIENT_ID=
NETEASE_OIDC_CLIENT_SECRET=
NETEASE_OIDC_REDIRECT_URI=http://localhost:3001/auth/callback/netease
NETEASE_OIDC_ISSUER=https://open.netease.com

# 日志
LOG_LEVEL=info
CORS_ORIGINS=http://localhost:5173
```

### 9.2 快速启动

```bash
# 1. 安装依赖
cd server
npm install

# 2. 初始化数据库 & 种子数据
npx prisma migrate dev --name init
npx prisma db seed

# 3. 创建数据目录
mkdir -p data/uploads data/generated data/thumbnails data/avatars data/exports logs

# 4. 启动服务
npm run dev         # 端口 3001

# 5. 另开终端启动前端
cd ..
npm run dev         # 端口 5173
```

### 9.3 服务目录结构

```
server/
├── src/
│   ├── index.ts              # Fastify 入口
│   ├── plugins/
│   │   ├── auth.ts           # JWT 验证 Hook
│   │   ├── cors.ts           # CORS 配置
│   │   └── rateLimit.ts      # 内存限流
│   ├── routes/
│   │   ├── auth.ts           # /auth/*
│   │   ├── users.ts          # /api/v1/users
│   │   ├── canvases.ts       # /api/v1/canvases
│   │   ├── assets.ts         # /api/v1/assets（本地磁盘）
│   │   ├── ai.ts             # /api/v1/ai（内存队列）
│   │   ├── adminPrompts.ts   # /admin/prompts
│   │   └── health.ts         # /health
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── file.service.ts   # 本地磁盘读写
│   │   ├── dreammaker.ts     # DreamMaker API
│   │   └── prompt.service.ts # 提示词 + 内存缓存
│   ├── queues/
│   │   └── index.ts          # p-queue 内存队列
│   ├── cache/
│   │   └── promptCache.ts    # Map 内存缓存
│   ├── db/
│   │   └── prisma.ts         # Prisma Client 单例
│   └── startup.ts            # 启动时恢复任务
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts               # 初始提示词种子
├── data/                     # ← 加入 .gitignore
├── logs/                     # ← 加入 .gitignore
├── .env.local                # ← 加入 .gitignore
├── package.json
└── tsconfig.json
```

### 9.4 `.gitignore` 补充

```gitignore
server/data/
server/logs/
server/.env.local
server/prisma/*.db
server/prisma/*.db-journal
```

---

## 10. 第二阶段迁移路线图

> 当产品验证完成、需要多用户 / 云端部署时，按以下顺序迁移，**业务逻辑代码改动极小**（只换数据源）。

| 步骤 | 内容 | 改动范围 |
|------|------|---------|
| ① 数据库 | SQLite → PostgreSQL 16 | 修改 `prisma/schema.prisma` 的 `provider`，重新 migrate |
| ② 文件存储 | 本地磁盘 → 阿里云 OSS / 网易云 NOS | 替换 `file.service.ts` 实现，接口不变 |
| ③ 缓存 | 内存 Map → Redis 7 | 替换 `promptCache.ts`，加 Redis 连接 |
| ④ 任务队列 | p-queue → BullMQ | 替换 `queues/index.ts`，加 Worker 进程 |
| ⑤ Token 存储 | SQLite sessions → Redis | `auth.service.ts` 中换 `redis.set` |
| ⑥ 短信 | console.log → 网易云信 SMS API | `auth.service.ts` 中加 SMS 调用 |
| ⑦ 传输安全 | HTTP → HTTPS（Nginx + Certbot）| Nginx 配置，代码零改动 |
| ⑧ 监控 | Pino 文件日志 → Prometheus + Grafana | 加 `prom-client` 指标上报 |

---

*本文档随项目迭代持续更新。如有变更请同步修改此文件。*
