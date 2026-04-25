# AGENTS.md - Claude Desktop App

## 项目概述

Electron 桌面应用：React 前端 + Express Bridge Server + Claude Code 引擎（Bun 运行）。

```
┌─────────────────────────────────────────┐
│ Electron 主进程 (electron/main.cjs)      │
│   窗口管理、IPC、自动更新                 │
└───────────────┬─────────────────────────┘
                │ HTTP (:30080)
┌───────────────▼───────────────┐
│ Bridge Server (electron/)      │
│   对话 CRUD、Chat → spawn 引擎  │
│   OpenAI ↔ Anthropic 格式代理   │
└───────────────┬───────────────┘
                │ stdin/stdout
┌───────────────▼───────────────┐
│ Claude Code 引擎 (engine/)     │
│   Bun 运行，19+ 内置工具         │
└────────────────────────────────┘
```

## 开发命令

```bash
npm run dev              # Vite dev server (端口 3000)
npm run build            # Vite 构建 → dist/
npm run electron:dev      # vite build + electron .
npm run electron:build    # vite build + electron-builder (打包)
npm run electron:build:win|mac|linux
```

依赖安装会自动触发 `npm run engine:install`（engine 目录的 bun install）。

## 目录结构

| 路径 | 说明 |
|------|------|
| `src/` | React 前端主源码（含 App.tsx 路由、components、api.ts） |
| `src/components/` | 主要 UI 组件（MainContent、Sidebar、SettingsPage 等） |
| `src/components/ui/` | shadcn/ui 组件 |
| `src/lib/utils.ts` | shadcn `@/lib/utils` 别名目标（需创建） |
| `electron/` | Electron 主进程：main.cjs、bridge-server.cjs、preload.cjs |
| `electron/bridge-server.cjs` | Bridge 服务端（Express :30080） |
| `engine/` | Claude Code 引擎（Bun 项目，bin/、src/、preload.ts 等） |
| `components/` | 根目录的简单骨架 App（与 src/ 并存，别混淆） |

## 前端开发注意事项

- `npm run dev` 后 Vite proxy 将 `/api` 代理到 `http://127.0.0.1:30080`
- shadcn/ui `@/` 别名指向项目根目录（见 tsconfig.json paths）
- shadcn components 放在 `src/components/ui/`，通过 `src/lib/utils` 中的 cn 函数使用
- Tailwind 配置了 `src/index.css`；Claude 主题色通过 CSS 变量（`.claude-*` 类）

## 代码修改热更新

| 修改内容 | 需要操作 |
|----------|----------|
| `src/` 前端源码 | `npx vite build` + 重启 Electron |
| `electron/bridge-server.cjs` | 重启 Electron 即可 |
| `engine/src/` 引擎源码 | 下次 spawn 引擎时自动生效（不改源码） |

## 引擎相关

- 引擎是 Claude Code 的克隆版本（Bun 运行）
- 引擎源码在 `engine/src/`（TypeScript）
- 引擎的 `bin/` 目录需要 bun 二进制（CI 构建时会复制）
- `engine/.env` 包含本地配置

## CI / 构建

- GitHub Actions (`build.yml`)：打 tag 触发 build + publish 到 GitHub Releases
- 构建产物自动同步到成都服务器（47.108.25.68）供自动更新
- Windows 构建需要 nsis；mac 生成 dmg/zip；Linux 生成 AppImage/deb

## 测试

- 测试文件：`.test.cjs` / `.test.ts` 散落在各目录
- 运行方式：`node xxx.test.cjs` 或直接执行
- 没有统一的 test runner 脚本

## 其他

- 没有 TypeScript 严格检查脚本（tsconfig `noEmit: true`）
- 没有 ESLint/Prettier 配置
- Skills 目录：`~/.claude/skills/`（引擎在运行时加载）
