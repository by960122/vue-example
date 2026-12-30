# vue-example

基于 **Vue 3 + TypeScript + Vite** 的初始示例工程（由 `create-vue` 脚手架生成）。
运行后展示的是 Vue 官方欢迎页：左侧 Logo + "You did it!" 标题，右侧 Documentation / Tooling / Ecosystem / Community / Support 五组资源链接。

## 环境要求

- Node.js `^22.18.0 || >=24.12.0`（见 `package.json` 的 `engines` 字段）
- 推荐使用 WebStorm，或 [VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 插件（使用 VS Code 时请禁用 Vetur）

## 快速开始

```sh
# 安装依赖
npm install

# 启动开发服务器（热更新），访问 http://localhost:5111
npm run dev

# 类型检查 + 生产构建（产物输出到 dist/）
npm run build

# 本地预览生产构建产物
npm run preview
```

> 端口在 `vite.config.ts` 中固定为 **5111**（`strictPort: true`，被占用时直接报错而不是自动换端口）。

## 目录结构

```
├── index.html                  # 唯一的 HTML 入口，只有一个空的 <div id="app">
├── vite.config.ts              # Vite 配置：vue 插件、devtools、端口 5111、@ 别名
├── src/
│   ├── main.ts                 # JS 入口：创建 Vue 应用并挂载到 #app
│   ├── App.vue                 # 根组件：页面整体布局（header + main）
│   ├── assets/
│   │   ├── base.css            # 全局基础样式（颜色变量、reset）
│   │   ├── main.css            # 全局样式入口，@import base.css，定义 #app 布局
│   │   └── logo.svg            # Vue Logo
│   └── components/
│       ├── HelloWorld.vue      # 绿色大标题 "You did it!"
│       ├── TheWelcome.vue      # 右侧五组欢迎条目
│       ├── WelcomeItem.vue     # 单个条目的通用布局（icon/heading/内容 三个插槽）
│       └── icons/              # 五个 SVG 图标组件
└── env.d.ts                    # 让 TS 识别 Vite 客户端类型
```

## 页面是如何加载的（从 index.html 到完整界面）

`index.html` 看起来只有一个空 `<div>`，整个界面是靠下面这条链路一步步"长"出来的：

```
浏览器请求 /
  └─ index.html
       └─ <script type="module" src="/src/main.ts">   ← 唯一的线索
            └─ main.ts
                 ├─ import './assets/main.css'         → 全局样式注入页面
                 └─ createApp(App).mount('#app')       → Vue 接管空 div
                      └─ App.vue（根组件）
                           ├─ <img src="./assets/logo.svg">   → Logo
                           ├─ <HelloWorld msg="You did it!">  → 左侧标题
                           └─ <TheWelcome>                    → 右侧内容
                                └─ 5 × <WelcomeItem>          → 每组条目
                                     └─ icons/Icon*.vue       → 条目前的图标
```

1. **`index.html` 是入口壳子**：`<body>` 里只有 `<div id="app"></div>` 和一行
   `<script type="module" src="/src/main.ts">`。这就是 SPA（单页应用）的典型结构——HTML 不提供内容，只提供挂载点。
2. **Vite 让浏览器直接"认识" TS 和 .vue**：浏览器本身不能执行 `.ts` / `.vue`。开发时 Vite 服务器拦截这些请求，用 esbuild / `@vitejs/plugin-vue` 实时编译成标准 JS 模块返回，所以 `index.html` 里可以直接引用 `/src/main.ts`。
3. **`main.ts` 创建并挂载应用**：先 `import './assets/main.css'`（Vite 会把 CSS 注入页面），然后
   `createApp(App).mount('#app')`——以 `App.vue` 为根组件创建 Vue 应用，渲染结果替换掉那个空 `<div>`。
4. **`App.vue` 决定页面骨架**：模板分 `<header>`（Logo + `HelloWorld`）和 `<main>`（`TheWelcome`）两块；
   宽屏（≥1024px）时 `main.css` 把 `#app` 设为两列 grid，形成左右布局。
5. **组件层层展开**：`TheWelcome.vue` 用 5 个 `WelcomeItem` 渲染五组条目，通过 `#icon` / `#heading` 具名插槽传入图标和标题，正文写在默认插槽里。每个 `.vue` 文件的 `<style scoped>` 只作用于自身。
6. **构建时殊途同归**：`npm run build` 后，Vite 把这条依赖链打包成带 hash 的 JS/CSS 文件，并自动改写 `dist/index.html` 注入 `<script>` / `<link>` 标签——入口仍然是那个空 `<div id="app">`。

## 类型检查说明

TypeScript 原生不认识 `.vue` 文件的类型，因此本项目用 `vue-tsc` 代替 `tsc` 做类型检查（`npm run type-check`，已包含在 `npm run build` 中）。

## 自定义配置

参见 [Vite 配置参考](https://vite.dev/config/)。当前 `vite.config.ts` 已配置：

- `@vitejs/plugin-vue`：编译 `.vue` 单文件组件
- `vite-plugin-vue-devtools`：开发时页面内嵌 Vue DevTools
- `server.port: 5111` + `strictPort: true`：固定开发端口
- `@` 别名指向 `src/` 目录