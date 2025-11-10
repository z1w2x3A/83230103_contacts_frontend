# 前端代码风格与约定（codestyle.md）

本文件针对当前项目的单文件前端（`contacts.html`）及其可能拆分后的 `HTML/CSS/JS` 文件给出统一的代码风格、命名规范与最佳实践，便于多人协作与后续维护。

---
## 一、总体约定
- 语言：中文注释与文档（代码内注释可使用英文变量同时辅以中文说明）。
- 文件：项目可继续使用单文件 `contacts.html`，或拆分为 `contacts.html`、`styles.css`、`app.js`。拆分后请在 HTML 中用相对路径引用。  
- 缩进：统一使用 **2 个空格**缩进（HTML/JS/CSS 均一致）。
- 行长：建议不超过 120 个字符，长字符串或长属性换行处理。

---
## 二、目录与文件命名
示例推荐结构（可选）：
```
frontend/
├─ contacts.html
├─ css/
│  └─ styles.css
└─ js/
   └─ app.js
```
- 文件名小写、短横线分隔（`styles.css`、`app.js`）。
- 目录按功能分：`css/`、`js/`、`assets/`（图片、图标）等。

---
## 三、HTML 规范
- 文档声明与 meta：使用 `<!DOCTYPE html>`，设置 `lang` 与 `viewport`。
- 语义化标签：优先使用 `<header>`、`<main>`、`<section>`、`<aside>`、`<footer>` 等。
- 表单元素：每个 `input` 要设置 `id` 并与 `<label for="...">` 配合，便于无障碍访问（当前项目中若使用占位符，请在必要时补充 label）。
- ARIA：对可交互区域加入 `role` 或 `aria-*`，例如 `role="search"`、`aria-label` 提高可访问性。
- 注释：用 HTML 注释 `<!-- ... -->` 说明结构与区域（只写必要说明）。

示例：
```html
<form id="loginForm" aria-label="login form">
  <label for="loginUsername" class="sr-only">用户名</label>
  <input id="loginUsername" placeholder="用户名" required />
</form>
```

---
## 四、CSS 规范
- 预处理器：当前项目使用原生 CSS；未来可考虑使用 SCSS 但要在团队达成一致。
- 变量：使用 `:root` 定义颜色/间距/圆角等自定义属性（已在项目中使用）。
- 命名：采用简洁的类名，避免过度嵌套。推荐 BEM 风格或小型项目的短平命名：`.panel`, `.list-grid`, `.contact-card`。
- 布局：优先使用 Flexbox / CSS Grid；保持响应式设计（使用 `@media` 断点）。
- 选择器：避免使用高优先级选择器（如过多层级 `.a .b .c`），尽量使用类选择器。
- 注释：复杂样式块前加注释说明用途与依赖关系。
- 顺序：建议按 **布局（layout）→ 组件（component）→ 状态（state）→ 响应式（responsive）** 排序规则书写 CSS。

示例（变量与注释）：
```css
:root {
  --accent: #0a84ff;
  --muted: #6b7280;
}

.header { display:flex; align-items:center; }
```

---
## 五、JavaScript 规范
- 文件组织：若拆分，主入口为 `app.js`，其他功能模块可拆为 `api.js`、`ui.js` 等。
- 代码风格：使用 ES6+ 语法（`const` / `let`、箭头函数、模板字符串、async/await）。
- 变量命名：使用驼峰式（camelCase），DOM 缓存变量推荐以 `$` 前缀或 `el` 后缀，如 `const $searchInput` 或 `const searchInputEl`。
- 函数命名：使用动词开头，语义清晰，如 `loadAndRenderContacts()`、`confirmAndDelete()`。
- 异步请求：统一通过 `fetch()` 调用后端，使用 `async/await` 并用 `try/catch` 处理异常；对 API 返回做 `res.ok` 检查并读取 `res.json()`。
- 状态管理：前端使用内存变量（例如 `currentUserId`、`contactsCache`）时应在注释中说明生命周期与刷新行为。
- 事件绑定：在 DOM 完全加载后绑定事件（例如 `DOMContentLoaded` 或将 script 放在 body 末尾）。
- 防注入：对用户可见文本使用简单的 HTML 转义函数 `escapeHtml()`，避免直接插入未过滤的字符串到 `innerHTML` 中，或优先使用 `textContent`。
- 表单处理：在提交前做基本校验（必填项、格式），并给出用户友好提示。

示例（fetch 模式）：
```js
try {
  const res = await fetch(`${API_URL}/login`, {...});
  const data = await res.json();
  if (!res.ok) throw new Error(data.error || '请求失败');
} catch (err) {
  console.error(err);
  alert(err.message || '网络错误');
}
```

---
## 六、可访问性（Accessibility）
- 表单元素应有 `label` 或 `aria-label`。  
- 交互控件（按钮、链接）应能通过键盘操作（`Enter`/`Space`）。  
- 视觉对比度：确保文本与背景色有足够对比（尤其是主要按钮与文本）。

---
## 七、安全与隐私
- 不要在前端存明文密码。所有认证/登录逻辑由后端处理后仅返回最小必要信息（例如 `user_id` 或 token）。
- 在生产环境推荐使用 HTTPS（TLS）。
- 前端仅做输入校验，真正的权限校验与数据校验必须在后端实现（不要信任前端数据）。

---
## 八、调试与日志
- 浏览器调试：使用 DevTools 的 Console 与 Network 面板排查请求与渲染问题。  
- 前端日志：仅在开发或调试时打印 `console.log`，生产代码应移除或用更成熟的日志方案。

---
## 九、测试建议
- 手工测试：注册、登录、添加、编辑、删除、搜索、多用户间数据隔离、异常场景（网络中断）。
- 自动化：后续可为关键 API 写集成测试，前端可使用 Cypress / Playwright 做端到端测试。

---
## 十、编码示例与片段
- DOM 简写：`const $ = id => document.getElementById(id);`（在项目中已使用）
- HTML 转义：
```js
function escapeHtml(str) {
  if(!str) return '';
  return String(str).replace(/&/g,'&amp;').replace(/</g,'&lt;')...;
}
```

---
