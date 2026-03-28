# 小智 ESP32 Server — 全流程部署与开发指南

> 本文档涵盖从零启动整个系统到本地开发移动端、调试 API 的完整流程。

---

## 📋 目录

1. [系统架构概览](#1-系统架构概览)
2. [服务器端部署（Docker Compose 一键启动）](#2-服务器端部署)
3. [各服务验证与管理](#3-各服务验证与管理)
4. [移动端（manager-mobile）本地开发](#4-移动端本地开发)
5. [在浏览器中测试 H5](#5-在浏览器中测试-h5)
6. [在手机上模拟/预览](#6-在手机上模拟预览)
7. [查看 API 请求与响应数据（调试技巧）](#7-查看-api-请求与响应数据)
8. [生产构建与部署](#8-生产构建与部署)
9. [常见问题 FAQ](#9-常见问题-faq)

---

## 1. 系统架构概览

```
┌──────────────────────────────────────────────────────────────┐
│                     阿里云服务器 114.55.4.237                 │
│                                                              │
│  ┌─────────────────┐  ┌──────────────────────────────────┐   │
│  │   MySQL 3306    │  │  xiaozhi-esp32-server-web :8002   │   │
│  │ (xiaozhi-esp32- │  │  ┌────────────┐ ┌─────────────┐  │   │
│  │  server-db)     │  │  │ Nginx      │ │ Java Spring │  │   │
│  └─────────────────┘  │  │ (前端静态)  │ │ Boot API    │  │   │
│                       │  └────────────┘ └─────────────┘  │   │
│  ┌─────────────────┐  └──────────────────────────────────┘   │
│  │  Redis 6379     │                                         │
│  │ (xiaozhi-esp32- │  ┌──────────────────────────────────┐   │
│  │  server-redis)  │  │  xiaozhi-esp32-server             │   │
│  └─────────────────┘  │  Python WebSocket :8000            │   │
│                       │  HTTP 视觉接口    :8003            │   │
│                       └──────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                     本地 Mac 开发机                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  manager-mobile (H5 Dev Server)                      │    │
│  │  http://localhost:9000                                │    │
│  │  Vite 代理 /xiaozhi → 114.55.4.237:8002/xiaozhi      │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### 四个 Docker 容器

| 容器名 | 角色 | 端口 | 说明 |
|--------|------|------|------|
| `xiaozhi-esp32-server-db` | MySQL 数据库 | 3306（内部） | 存储用户、设备、配置等数据 |
| `xiaozhi-esp32-server-redis` | Redis 缓存 | 6379（内部） | 会话、缓存、验证码等 |
| `xiaozhi-esp32-server-web` | Java API + Nginx 前端 | **8002**（外部） | Spring Boot 后端 API + Vue 管理后台 |
| `xiaozhi-esp32-server` | Python WebSocket 服务 | **8000**, **8003** | AI 语音对话 + 视觉分析 |

---

## 2. 服务器端部署

### 2.1 SSH 连接服务器

```bash
ssh -i ~/.ssh/abc root@114.55.4.237
```

### 2.2 进入部署目录

```bash
cd /opt/xiaozhi-deploy
```

### 2.3 一键启动所有服务

```bash
docker compose up -d
```

这条命令会按依赖顺序启动 4 个容器：
1. **MySQL** → 先启动，等待 healthcheck 通过
2. **Redis** → 先启动，等待 healthcheck 通过
3. **Java + Nginx (web)** → 等 MySQL 和 Redis 健康后启动
4. **Python (server)** → 等 MySQL 和 Redis 后启动

### 2.4 启动顺序原理

```yaml
# docker-compose.yml 中的依赖关系
xiaozhi-esp32-server-web:
  depends_on:
    xiaozhi-esp32-server-db:
      condition: service_healthy    # 等 MySQL 健康
    xiaozhi-esp32-server-redis:
      condition: service_healthy    # 等 Redis 健康

xiaozhi-esp32-server:
  depends_on:
    - xiaozhi-esp32-server-db       # 等 DB 启动
    - xiaozhi-esp32-server-redis    # 等 Redis 启动
```

---

## 3. 各服务验证与管理

### 3.1 查看所有容器状态

```bash
docker compose ps
```

正常输出示例：
```
NAME                          STATUS                    PORTS
xiaozhi-esp32-server          Up 2 hours                0.0.0.0:8000->8000/tcp, 0.0.0.0:8003->8003/tcp
xiaozhi-esp32-server-web      Up 2 hours                0.0.0.0:8002->8002/tcp
xiaozhi-esp32-server-db       Up 2 hours (healthy)      3306/tcp
xiaozhi-esp32-server-redis    Up 2 hours (healthy)      6379/tcp
```

### 3.2 查看单个容器日志

```bash
# Java 后端 + Nginx 日志
docker logs -f xiaozhi-esp32-server-web --tail 100

# Python WebSocket 服务日志
docker logs -f xiaozhi-esp32-server --tail 100

# MySQL 日志
docker logs -f xiaozhi-esp32-server-db --tail 50

# Redis 日志
docker logs -f xiaozhi-esp32-server-redis --tail 50
```

### 3.3 重启单个服务

```bash
# 重启 Java 后端（不影响数据库）
docker compose restart xiaozhi-esp32-server-web

# 重启 Python 服务
docker compose restart xiaozhi-esp32-server

# 重启全部
docker compose restart
```

### 3.4 停止和销毁

```bash
# 停止所有容器（保留数据）
docker compose stop

# 停止并删除容器（数据在 volume 中保留）
docker compose down

# 停止并删除容器 + 数据卷（⚠️ 会丢失数据库数据！）
docker compose down -v
```

### 3.5 验证各服务

```bash
# 验证 Java API 是否正常
curl http://localhost:8002/xiaozhi/user/captcha
# 应返回 JSON，包含 code=200 和验证码图片 base64

# 验证 Web 管理后台页面
curl -I http://localhost:8002/
# 应返回 HTTP 200

# 验证 Python WebSocket 端口
curl http://localhost:8000/
# 或者检查端口监听
ss -tlnp | grep 8000
```

---

## 4. 移动端本地开发

### 4.1 环境要求

| 工具 | 最低版本 | 检查命令 |
|------|---------|---------|
| Node.js | ≥ 18 | `node -v` |
| pnpm | ≥ 7.30（推荐 10.x） | `pnpm -v` |

安装 pnpm（如果没有）：
```bash
npm install -g pnpm@latest
```

### 4.2 进入移动端项目目录

```bash
cd /Users/gecko/Desktop/xiaozhi-esp32-server/main/manager-mobile
```

### 4.3 安装依赖

```bash
pnpm install
```

> 首次安装大约需要 1-3 分钟，会下载 uni-app、Vue 3、wot-design-uni 等依赖。

### 4.4 启动 H5 开发服务器

```bash
pnpm dev:h5
```

启动后终端输出：
```
vite v5.2.8 dev server running at:

  ➜  Local:   http://localhost:9000/
  ➜  Network: http://192.168.1.72:9000/
```

> **注意**：如果 9000 端口被占用，Vite 会自动递增尝试 9001、9002……

### 4.5 环境变量说明

开发模式使用 `env/.env.development`：

```dotenv
# H5 端的请求基础路径（走 Vite 代理，所以是相对路径）
VITE_SERVER_BASEURL= '/xiaozhi'

# Vite 代理目标（将 /xiaozhi 请求转发到远程服务器）
VITE_APP_PROXY_TARGET= 'http://114.55.4.237:8002/xiaozhi'
VITE_APP_PROXY=true
```

**代理链路图：**
```
浏览器请求 → http://localhost:9000/xiaozhi/user/login
          ↓ Vite dev server 代理
          → http://114.55.4.237:8002/xiaozhi/user/login
          ↓ 服务器 Nginx
          → Java Spring Boot 处理请求
          ↓ 返回响应
          → 浏览器收到数据
```

### 4.6 如果要连接本地后端

如果你在本地也跑了 Java 后端，修改 `env/.env.development`：
```dotenv
VITE_APP_PROXY_TARGET= 'http://localhost:8002/xiaozhi'
```

---

## 5. 在浏览器中测试 H5

### 5.1 打开浏览器

启动 `pnpm dev:h5` 后，在 Chrome 中打开：
```
http://localhost:9000/
```

### 5.2 模拟手机尺寸（推荐）

因为这是移动端 UI，在电脑浏览器上默认会显示为全宽，体验不好。推荐使用 Chrome 的设备模拟：

1. 按 **F12**（或 `Cmd + Option + I`）打开 DevTools
2. 点击左上角的 **📱 设备切换按钮**（Toggle Device Toolbar），或按 `Cmd + Shift + M`
3. 在顶部下拉菜单选择设备：
   - **iPhone 14 Pro** (390 × 844)
   - **iPhone SE** (375 × 667)
   - **Samsung Galaxy S20** (360 × 800)
   - 或自定义 **375 × 812**（推荐）

### 5.3 测试流程

1. 打开 `http://localhost:9000/` → 自动跳转到登录页
2. 点击 **"基础注册"** → 跳转到注册页，填写用户名、密码、验证码
3. 注册成功后回到登录页，用刚注册的账号登录
4. 登录成功 → 进入首页，可以看到设备列表等功能

---

## 6. 在手机上模拟/预览

### 方式一：同一局域网访问（最简单）

前提：手机和电脑在同一个 WiFi 网络下。

1. 启动 `pnpm dev:h5` 后，注意终端输出的 **Network** 地址：
   ```
   ➜  Network: http://192.168.1.72:9000/
   ```
2. 在手机浏览器中打开该地址：`http://192.168.1.72:9000/`
3. 手机上即可看到完整的移动端页面

> **注意**：Vite 配置了 `host: '0.0.0.0'`，所以局域网设备可以访问。

### 方式二：Chrome 远程调试（Android）

1. Android 手机通过 USB 连接电脑
2. 手机开启 **开发者选项** → **USB 调试**
3. Chrome 地址栏输入 `chrome://inspect`
4. 找到你的设备，点击 **inspect** 即可在电脑上看到手机上的页面并调试

### 方式三：微信小程序模式（需微信开发者工具）

```bash
pnpm dev:mp-weixin
```
- 会编译出微信小程序代码到 `dist/dev/mp-weixin/`
- 用微信开发者工具打开该目录即可预览

### 方式四：App 模式（需 HBuilderX）

```bash
pnpm dev:app
```
- 需要安装 HBuilderX 并配置 Android/iOS 模拟器
- 一般用于最终发布阶段

---

## 7. 查看 API 请求与响应数据

### 7.1 Chrome DevTools — Network 面板（最常用）

这是查看 API 交互数据最直接的方式：

1. 打开 `http://localhost:9000/`
2. 按 **F12** 打开 DevTools
3. 切换到 **Network（网络）** 标签
4. 勾选 **Fetch/XHR** 过滤器（只看 API 请求）
5. 在页面上操作（比如点登录、点注册）
6. 看到请求列表后，**点击某个请求**：

   | 子标签 | 看什么 |
   |--------|--------|
   | **Headers** | 请求 URL、请求方法(POST/GET)、状态码、请求头(Authorization 等) |
   | **Payload** | 请求体（你发送的数据，如 `{username: "test", password: "123"}`) |
   | **Preview** | 响应数据（JSON 格式化预览） |
   | **Response** | 响应原始文本 |

#### 示例：查看登录请求

```
请求 URL:  http://localhost:9000/xiaozhi/user/login
请求方法:  POST
状态码:    200 OK

Payload（请求体）:
{
  "username": "testuser",
  "password": "加密后的密码",
  "captchaId": "xxx",
  "captchaCode": "abcd"
}

Response（响应）:
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "token": "eyJhbGciOiJIUz...",
    "userInfo": { ... }
  }
}
```

### 7.2 Console 面板 — 代码中已有日志

在 `src/http/request/alova.ts` 中已经内置了日志输出：

```typescript
// 第 61 行 — 每个请求都会打印是否忽略认证
console.log('ignoreAuth===>', ignoreAuth)

// 第 85 行 — 每个响应都会打印完整 response 对象
console.log(response)
```

所以你只需要在 DevTools 的 **Console** 标签中，就能看到每个 API 的完整响应数据。

### 7.3 手动添加更多日志

如果想看更详细的数据，可以在 `alova.ts` 中添加日志：

```typescript
// 在 beforeRequest 的 onAuthRequired 中加（约第 55 行）：
console.log('📤 请求 URL:', method.url)
console.log('📤 请求参数:', method.data)
console.log('📤 请求头:', method.config.headers)

// 在 responded 的 onSuccess 中加（约第 85 行之后）：
console.log('📥 响应状态码:', statusCode)
console.log('📥 响应数据:', rawData)
```

### 7.4 在具体页面中添加日志

比如想看登录页的交互，在对应的 `.vue` 文件中：

```typescript
// 在 login/index.vue 的登录方法中
const handleLogin = async () => {
  try {
    console.log('🔐 登录参数:', loginForm)
    const result = await loginByPassword(loginForm)
    console.log('✅ 登录结果:', result)
  } catch (error) {
    console.error('❌ 登录失败:', error)
  }
}
```

### 7.5 Vue DevTools 扩展（可选）

1. Chrome 安装 [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 扩展
2. 打开页面后，DevTools 会多出一个 **Vue** 标签
3. 可以查看组件树、组件状态（data/props/computed）、Pinia 状态等

---

## 8. 生产构建与部署

### 8.1 构建 H5 生产版本

```bash
cd main/manager-mobile
pnpm build:h5
```

构建输出在 `dist/build/h5/` 目录中，是纯静态文件（HTML + JS + CSS）。

### 8.2 生产环境配置

生产构建使用 `env/.env.production`：
```dotenv
VITE_APP_PROXY=false           # 生产环境不用 Vite 代理
VITE_DELETE_CONSOLE=true       # 删除所有 console.log
# 需要设置实际的 API 地址：
VITE_SERVER_BASEURL= 'http://114.55.4.237:8002/xiaozhi'
```

### 8.3 部署到服务器

将 `dist/build/h5/` 中的文件上传到服务器的 Nginx 目录，或配置 Nginx 反向代理：

```bash
# 方法一：直接 SCP 上传
scp -i ~/.ssh/abc -r dist/build/h5/* root@114.55.4.237:/opt/xiaozhi-deploy/mobile-h5/

# 方法二：在服务器上配置 Nginx 站点
# 在 Nginx 中新增 server block，指向 /opt/xiaozhi-deploy/mobile-h5/
```

---

## 9. 常见问题 FAQ

### Q: `pnpm dev:h5` 启动后端口不是 9000？
**A:** 9000 端口被占用了，Vite 会自动递增（9001, 9002...）。想释放端口：
```bash
lsof -i :9000     # 查看谁占用了
kill -9 <PID>     # 杀掉占用进程
```

### Q: 页面空白 / 请求报 CORS 错误？
**A:** 检查 `env/.env.development` 中的 `VITE_APP_PROXY` 是否为 `true`，代理是否配置正确。H5 开发模式必须通过 Vite 代理来避免跨域。

### Q: 注册/登录报错但看不到错误信息？
**A:** 打开 DevTools Console 查看 `console.log(response)` 的输出。如果完全没有输出，检查请求是否真的发出了（Network 标签）。

### Q: 服务器容器不断重启？
**A:** 
```bash
# 查看容器日志找原因
docker logs xiaozhi-esp32-server-web --tail 200
# 常见原因：内存不足（OOM）、数据库连接失败、配置错误
```

### Q: 如何更新代码后重新部署？
**A:**
```bash
# 在服务器上
cd /opt/xiaozhi-esp32-server
git pull

# 重新构建镜像
docker build -f Dockerfile-web -t xiaozhi-esp32-server:web_latest .
docker build -f Dockerfile-server -t xiaozhi-esp32-server:server_latest .

# 重启容器
cd /opt/xiaozhi-deploy
docker compose up -d
```

### Q: 手机上访问局域网地址打不开？
**A:** 
1. 确认手机和电脑在同一个 WiFi
2. 确认电脑防火墙没有阻止 9000 端口
3. macOS：系统设置 → 网络 → 防火墙 → 确认未阻止 Node.js

---

## 📝 快速参考卡片

```
┌─────────────────────────────────────────────────────┐
│  服务器 SSH:  ssh -i ~/.ssh/abc root@114.55.4.237   │
│  部署目录:    /opt/xiaozhi-deploy                    │
│  启动全部:    docker compose up -d                   │
│  查看状态:    docker compose ps                      │
│  查看日志:    docker logs -f <容器名> --tail 100      │
│                                                     │
│  移动端目录:  main/manager-mobile                    │
│  安装依赖:    pnpm install                           │
│  启动开发:    pnpm dev:h5                            │
│  构建生产:    pnpm build:h5                          │
│  本地访问:    http://localhost:9000/                  │
│  局域网访问:  http://192.168.1.72:9000/              │
│                                                     │
│  Web 管理台:  http://114.55.4.237:8002/              │
│  API 地址:    http://114.55.4.237:8002/xiaozhi/      │
│                                                     │
│  MySQL 密码:  Xiaozhi@2026!                          │
│  Redis 密码:  Xiaozhi@Redis2026!                     │
└─────────────────────────────────────────────────────┘
```
