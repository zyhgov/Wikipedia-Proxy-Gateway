![无需代理的中文维基百科](https://pub-3433f1b6996846838340064e4e5f75a4.r2.dev/images/klutravz4w7to_7849328529d94b329559527a0dbd0da8.jpg) 
# 📘 基于 Cloudflare Workers 的维基百科无障碍访问网关
# 无需代理的中文维基百科
# Proxy Free Chinese Wikipedia

> **作者**：杖雍皓  
> **联系方式**：wikipedia@zyhorg.ac.cn  
> **公开服务地址**（无需梯子/科学上网，直接访问）：  
> - 主引导页：https://wikipedia.zyhorg.cn/  
> - 核心服务入口：https://wikipedia.zyhorg.ac.cn/

---

## 🎯 项目目标

构建一个**零服务器、全球加速、自动改写、边缘缓存**的维基百科访问网关，使中国大陆用户无需任何特殊网络工具，即可流畅、完整地访问维基百科及其多媒体资源。

---

## 🖼️ 界面预览

| 登录 | 注册 |
| --- | --- |
| ![登录页面](登录页面.jpg) | ![注册页面](注册页面.jpg) |
| 登录页：电脑端左右分栏，右侧为背景图与站点标语 | 注册页：邮箱验证码与自部署安全验证，两步完成注册 |
| ![找回密码页面](找回密码页面.jpg) | ![登录后的维基百科首页与账号面板](登录成功维基百科首页（右侧为个人信息弹窗）.jpg) |
| 找回密码：用注册邮箱验证码自助重置密码 | 登录后：维基百科首页，右侧为可拖动的账号面板 |

---

## ⚙️ 基础设施要求

1. **Cloudflare 账户**（免费版即可）
2. **已接入 Cloudflare 的域名**（如 `zyhorg.ac.cn`）
3. **启用 Workers 与 Pages 服务**
4. **配置 DNS 与 Workers 路由**
5. **Cloudflare D1 数据库**（仅线上账号体系需要；本仓库 `worker.js` 是可独立运行的纯代理内核）

---

## 📂 部署流程详解

### 步骤 1：创建 Cloudflare Worker

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 **Workers & Pages** → **Create application** → **Create Worker**
3. 命名 Worker（如 `wiki-proxy-gateway`）
4. 粘贴 `worker.js` 核心代码（代码逻辑见下文“技术架构”部分）
5. 保存并部署

> ✅ **提示**：首次部署后，Worker 会获得一个临时子域名（如 `xxx.xxx.workers.dev`），后续将被自定义域名覆盖。

---

### 步骤 2：配置自定义路由

1. 在 Worker 编辑页面，进入 **Triggers** → **Routes**
2. 添加自定义路由：
   ```
   https://wikipedia.zyhorg.ac.cn/*
   ```
3. 保存。此操作将把所有匹配该路径的请求交由 Worker 处理。

> ⚠️ 注意：域名必须已在 Cloudflare DNS 中配置且状态为“Proxied”（橙色云朵图标）。

---

### 步骤 3：配置 DNS 记录

1. 进入 **DNS** → **Records**
2. 添加一条 CNAME 记录：
   - **Name**: `vpnwiki`
   - **Target**: `your-worker-name.your-subdomain.workers.dev`（上一步部署后系统生成的临时地址）
   - **Proxy status**: Proxied（橙色云朵）

> ✅ 验证：访问 `https://wikipedia.zyhorg.ac.cn/` 应返回维基百科首页，证明路由与 Worker 生效。

---

### 步骤 4：设置 Cloudflare Access（安全加固）

为防止滥用、爬虫与自动化攻击，建议配置 Access 策略：

1. 进入 **Zero Trust** → **Access** → **Applications**
2. 创建新应用：
   - **Name**: Wiki Proxy Access Control
   - **Domain**: `wikipedia.zyhorg.ac.cn`
3. 配置策略（Policy）：
   - **Action**: Allow
   - **Include** → **Any valid service token**（或按需设置 IP、国家、设备等条件）
   - （可选）添加 Bypass 规则供自己调试
4. 保存并启用

> ✅ 效果：未授权访问将跳转至登录/验证页，有效过滤恶意流量，保护免费配额。

---

## 🧠 技术架构与核心设计

线上服务完全运行在 Cloudflare 边缘网络上，没有自建服务器。本仓库包含反向代理内核（`worker.js`）与入口站前端（`index.html`、`aaabcd.js`、`style.css` 等）；线上完整服务在内核之上还叠加了账号体系（D1 + 邮件验证码）、桌面/移动视图适配和账号面板。

### 1. 技术选型

| 组件 | 选用 | 作用 |
| --- | --- | --- |
| 计算 | Cloudflare Workers | 路由、反向代理、HTML 改写、鉴权 |
| 数据库 | Cloudflare D1（SQLite） | 用户、会话、验证码、请求统计 |
| 缓存 | Workers Cache API | 页面与静态资源的边缘缓存 |
| 定时任务 | Cron Triggers | 清理过期会话与旧统计数据 |
| 自有资源 | Cloudflare R2 | 分享图、赞助二维码等静态文件 |

### 2. 请求链路

```
浏览器
  │
  ▼
入口站 wikipedia.zyhorg.cn（介绍页与公告）
  │
  ▼
Cloudflare 边缘节点 ── Worker（wikipedia.zyhorg.ac.cn）
  ├─ /__auth__/*    → 登录、注册、找回密码、账号接口
  ├─ 静态资源        → Cache API 命中则直接返回
  ├─ 页面请求        → 校验会话 → 读边缘缓存 → 回源 → HTMLRewriter 改写 → 返回
  └─ /__proxy__/*   → 代理 upload.wikimedia.org 等跨域资源
  │
  ▼
维基百科源站
```

Worker 先判断请求类型，再决定是否鉴权，最后决定走缓存还是回源，保证每一步只做必要的工作。

### 3. 反向代理与 HTML 流式改写

- **普通请求**（如 `/wiki/...`）：  
  自动代理至 `zh.wikipedia.org`，并使用 `HTMLRewriter` 流式改写页面内所有资源链接（`href`, `src`, `srcset`, `style` 等），将其转换为代理路径。

- **代理资源请求**（如 `/__proxy__/upload.wikimedia.org/...`）：  
  Worker 解析路径中的目标主机与路径，发起真实请求，获取资源后返回，并剥离限制性响应头（如 CSP、X-Frame-Options）。

### 4. 分层缓存策略

- **HTML 页面**：缓存 15 分钟（`max-age=900`），平衡新鲜度与性能。
- **静态资源**（图片、CSS、JS、字体等）：缓存 30 天（`max-age=2592000`），大幅减少源站请求，节省配额。
- **边缘缓存**：利用 `caches.default` + `cf.cacheEverything`，实现全球节点缓存。
- **缓存键区分视图**：桌面版与移动版的 HTML、CSS 完全不同，缓存键带上 `__v=m/d` 标记和版本号（如 `_v5`），改缓存逻辑后升级版本号即可让旧缓存自然失效。
- **只缓存成功结果**：`200` 且内容有效才写入缓存，`5xx` 立即重试一次；页面里还注入兜底脚本，样式表加载失败时自动带时间戳重载一次。

### 5. 账号体系：邮箱注册与会话管理

注册方式经历过「邮箱验证 → 邀请码 → 邮箱注册」三个阶段，目前**已取消邀请码**，用常用邮箱即可注册：

- **注册流程**：填写邮箱 → 页面完成安全验证 → 获取 6 位数字验证码（10 分钟内有效，同一邮箱 60 秒后可重发）→ 设置用户名、密码和访问目的 → 自动登录。
- **邮箱白名单**：腾讯、网易、新浪/搜狐/阿里、国内运营商、Gmail、Outlook、Apple、Yahoo、Proton、`.edu` 教育邮箱以及 `zyhorg.cn` 等官方域名，用来拦截一次性邮箱和批量注册；一个邮箱只能注册一个账号。
- **自助找回密码**：登录页「忘记密码？」→ 邮箱验证码 → 设置新密码；重置成功后删除该用户全部会话，所有设备都要用新密码重新登录。
- **会话校验分级**：HTML 页面与账号接口每次实时查库（按主键读，约 2 行）；图片、样式等子资源在同一会话 60 秒内复用上次结果，兼顾实时性与 D1 读取量。

### 6. 密码与账号安全

- 密码按 `pbkdf2$<迭代次数>$<盐>$<派生值>` 存储：PBKDF2-SHA256 + 每个用户独立随机盐；迭代次数写进格式里，日后提高强度不影响旧密码校验。
- 老密码在登录校验通过后用同一明文重新派生并写回，用户无感知完成升级；哈希比较使用常量时间比较，避免通过响应时间推测哈希值。
- 登录与验证码都有错误次数限制，超限临时锁定；获取验证码用的安全验证为自部署方案，页面打开即在后台完成，多数情况 1 秒内通过。

### 7. 健壮性与容错

- **Host 故障熔断**：若某上游主机（如 `upload.wikimedia.org`）连续失败，Worker 会将其加入本地失败列表 1 小时，避免重复无效请求。
- **回退机制**：当代理请求失败时，尝试直接请求原始 URL（不带自定义头），提高成功率。
- **方法白名单**：仅允许 `GET, HEAD, POST, OPTIONS`，拒绝非法请求。
- **友好错误页**：所有异常均返回结构化 HTML 错误提示，引导用户重试或访问源站。

### 8. 安全与合规

- **请求头净化**：移除 `X-Forwarded-For`, `CF-Connecting-IP` 等可能暴露用户或 Cloudflare 信息的头。
- **响应头净化**：移除 `Content-Security-Policy`, `X-Frame-Options` 等限制性头，确保页面内嵌资源正常加载。
- **User-Agent 伪装**：默认设置为常见浏览器 UA，避免被源站识别为爬虫。

### 9. 性能与成本控制

- **减少数据库读写**：请求计数先在内存累加再批量写入；超限状态用 Cache API 判断，命中时完全不访问 D1；登录时的多个写操作合并为一次 `env.DB.batch()`。
- **索引设计**：`users(username/email/created_at)`、`sessions(user_id/expires_at)` 等常用字段建索引，查询只取需要的字段，不用 `SELECT *`。
- **定时清理**：Cron Trigger 每天凌晨清理过期会话与旧统计，表保持精简，查询也就一直很快。

---

## 🚀 使用与维护

### 直接使用（推荐）

无需部署，直接访问以下地址即可体验完整功能：

- 引导页（含说明）：https://wikipedia.zyhorg.cn/
- 核心服务：https://wikipedia.zyhorg.ac.cn/

> ⚠️ 服务完全免费，运行在 Cloudflare 免费套餐上（Workers 免费额度为每日 100,000 次请求）。为了让服务能长期稳定开放，系统会统计请求量并限制高频访问；若配额耗尽，入口按钮会显示「系统维护中」，服务恢复后自动重新开放。

### 服务公告

- [维基百科镜像服务更新：邮箱注册与自助找回密码](https://feelindog.cn/news/wikipedia-mirror-email-registration-update)
- [维基百科镜像服务升级：邀请码注册、取消人机验证](https://feelindog.cn/news/wikipedia-mirror-upgrade-invite-code-registration)
- [Cloudflare Workers 维基百科镜像：架构设计与实现详解](https://feelindog.cn/news/cloudflare-workers-wikipedia-mirror)

### 自行部署

1. Fork 本仓库：[zyhgov/Wikipedia-Proxy-Gateway](https://github.com/zyhgov/Wikipedia-Proxy-Gateway)
2. 替换 `worker.js` 顶部的 `PROXY_HOST` 为你的自定义域名
3. 按本文档“部署流程”在 Cloudflare 创建 Worker、配置 DNS 与路由
4. （可选）配置 Access 策略，或自行搭建 D1 账号体系，进一步加固与扩展

---

## 🤝 致谢与支持

本项目由 **Zyhorg** 独立开发与维护，旨在推动知识自由获取。若您觉得项目有价值，欢迎通过以下方式支持：

- **微信赞助**  
  <img src="https://pub-3433f1b6996846838340064e4e5f75a4.r2.dev/images/wechat.jpg" alt="微信赞助二维码" style="zoom: 25%;" />

- **支付宝赞助**  
  <img src="https://pub-3433f1b6996846838340064e4e5f75a4.r2.dev/images/zhifubao.jpg" alt="支付宝赞助二维码" style="zoom:25%;" />

- **问题反馈**：📧 [wikipedia@zyhorg.ac.cn](mailto:wikipedia@zyhorg.ac.cn)

> 💡 您的支持是我持续优化与维护本项目的最大动力！

---

## 📜 版权声明

© 2025 杖雍皓. 保留所有权利。  
代码采用 MIT 许可证开源，使用时请保留原作者署名。

---

> **海纳百川，有容乃大。**  
> —— 杖雍皓

---
