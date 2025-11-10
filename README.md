# Contact Manager — 前端 README

这是单文件前端（`index.html`）的说明与使用指南。该前端使用 **原生 HTML/CSS/JavaScript（无框架）** 实现，UI 风格参考现代苹果设计，包含登录/注册、联系人增删改查、搜索等功能。前端通过 `fetch()` 与后端 REST API 交互 — **请勿修改后端接口或端点路径**，否则需同时调整前端中的 `API_URL`。

---

## 目录结构（简要）
本 README 假定你只有一个文件：
```
index.html
```
> 如果你把前端拆分为多个文件，请确保 `API_URL` 与脚本引用保持一致。

---

## 主要功能
- 用户认证：登录 / 注册（表单在同一页面切换）
- 联系人管理：新增、编辑（在左侧表单编辑并提交）、删除
- 联系人展示：全屏列表卡片式显示、响应式布局
- 搜索：顶部独立搜索输入 + 搜索按钮（支持姓名 / 电话 / 邮箱）；清除按钮恢复全部列表
- 统计：显示当前用户联系人总数
- 本地缓存：前端将已加载联系人缓存在 `contactsCache`，搜索在客户端进行，避免频繁请求

---

## 后端 API 要求（前端依赖）
前端假设后端提供下列接口（与本项目后端对应）：

- `POST /register`
- `POST /login`
- `POST /contacts`
- `GET /contacts/<user_id>`
- `PUT /contacts/<contact_id>`
- `DELETE /contacts/<contact_id>`

---

## 如何本地运行
1. 启动后端（Flask 服务）。
2. 修改前端代码中的 `API_URL` 为你的后端地址。
3. 直接双击打开 `index.html` 或运行：
   ```bash
   python -m http.server 8080
   ```
4. 打开浏览器访问 http://121.43.105.122

---
