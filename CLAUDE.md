# Vue 3 学习仓库

前端在 `my-first-vue-app/`，示例后端在 `api-backend/`。根目录放教程和独立示例。先确认修改的是哪一部分。

- 前端用 npm 和 Vite，保留锁文件和固定依赖版本。仅写 JavaScript 与 `.vue` 文件，不引入 TypeScript。
- 使用 Composition API 和 `<script setup>`，按功能组织状态、计算属性和方法。路由用 `useRoute()`、`useRouter()`，共享状态用 Pinia 组合式 `defineStore()`。Element Plus 在 `src/main.js` 全局注册。
- 本地模块用 `@/` 指向 `src/`，写全文件后缀，如 `@/views/Home.vue`。npm 包按包名导入。
- 在 `my-first-vue-app/` 下用 `npm run build` 验证。不要代跑 `npm run dev`，由用户启动开发服务器。配置改动后说明手动验证步骤，长期有效的配置约定记在这里。
- 以小例子解释原理，注释说明关键概念。完成一个功能后简要总结学到了什么，数据流复杂时可用 Mermaid 图。

继续学习前可查 [学习路线](frontend-learning-roadmap.md)。过去的学习进度、响应式原理、组件通信和旧环境记录见 [学习笔记](learning-history.md)。
