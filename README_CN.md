<div align="center">
  <img src="./icon.svg" alt="展示身份 Logo" width="72" height="72" />
  <h1>展示身份 (<code>local-display-identity</code>)</h1>
  <p><strong>在 DeepSeek Harness 中用本机昵称与头像遮罩侧栏和账号卡上的真实资料 —— 专为录屏、直播、会议共享与产品演示设计，不影响真实账号、余额与登录状态。</strong></p>

  <p>
    <a href="#-快速开始"><strong>快速开始</strong></a> ·
    <a href="./README.md">English</a> ·
    <a href="https://github.com/sysusicily/local-display-identity/issues">反馈 Bug</a> ·
    <a href="https://github.com/sysusicily/local-display-identity/discussions">社区讨论</a>
  </p>

  <p>
    <a href="https://github.com/sysusicily/local-display-identity/stargazers"><img src="https://img.shields.io/github/stars/sysusicily/local-display-identity?style=flat-square" alt="Stars" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-11654f?style=flat-square" alt="License: Apache-2.0" /></a>
    <a href="https://www.npmjs.com/package/@sysusicily/local-display-identity"><img src="https://img.shields.io/npm/v/@sysusicily/local-display-identity?style=flat-square&color=0f8a6c" alt="npm version" /></a>
    <img src="https://img.shields.io/badge/DSH-%3E%3D0.2.2--rc.5-3b5bdb?style=flat-square" alt="DSH >= 0.2.2-rc.5" />
    <img src="https://img.shields.io/badge/免重启-实时生效-7c3aed?style=flat-square" alt="免重启实时生效" />
  </p>
</div>

<div align="center">
  <img src="./assets/screenshots/zh/01-settings-display-identity.png" alt="展示身份 — 设置面板与侧栏实时预览" width="100%" />
</div>

---

## ✨ 为什么选择展示身份？

给别人演示、录教程或直播 **DeepSeek Harness (`dsh`)** 时，最怕屏幕左下角暴露真实姓名、手机号或私人头像。**展示身份 (`@sysusicily/local-display-identity`)** 用最干净的方式解决：

- ⚡ **免重启实时切换**：在「设置 → 展示身份」里拨动开关，侧栏账号启动器与账号身份卡瞬间切换，Desktop 客户端与 Web 端共用同一份配置。
- 🖼️ **自然原生观感（告别丑陋马赛克）**：自定义 1–32 字单行昵称（停输 300ms 自动保存）与可选 PNG/JPEG/WebP 头像（自动裁为 ≤128px 正方形），自带真实尺寸侧栏预览（行高 `44px`、头像 `24px`、昵称 `14px`）。
- 🔒 **生效期间停止拉取平台头像**：不再发起真实头像网络请求；未设头像时展示默认用户图标，绝不退回暴露手机号或邮箱。
- 💳 **真实账号数据 100% 不受影响**：联系方式、余额、用量、充值、登录态及外部「账号信息」页均为真实资料；点击 **「恢复真实显示」**（或禁用/卸载）立即复原。

```mermaid
flowchart LR
    S["设置 → 展示身份<br/>总开关 · 昵称 (1–32字) · 正方形头像 (≤128px)"] --> P["当前 DSH Profile<br/>停输 300ms 自动保存 · 无需重启插件"]
    P --> UI1["侧栏账号启动器<br/>展开：头像 + 昵称 · 收起：仅显示头像"]
    P --> UI2["设置「账号」身份卡<br/>展示遮罩身份 · 期间不再请求平台头像"]
    REAL["真实平台数据（原封不动）<br/>联系方式 · 余额 · 用量 · 充值 · 登录态"] -. "100% 保留" .-> UI2
```

---

## 📸 界面预览

<div align="center">
  <img src="./assets/screenshots/zh/02-sidebar-masked.png" alt="展示身份 — 生效后的侧栏遮罩效果" width="100%" />
  <p><sub><strong>生效后的主界面侧栏</strong> —— 左下角账号启动器实时替换为自定义本机头像与昵称，录屏、直播、会议演示零隐私泄露</sub></p>
</div>

---

## 📊 方案对比

| 能力维度 | 展示身份 | 浏览器打码插件 / F12 改 DOM | 专门切小号演示 |
| :--- | :---: | :---: | :---: |
| **原生支持 DSH 桌面端与 Web 端** | ✅ 同一份 profile 配置两端共用 | ❌ 仅限浏览器，刷新即失效 | ⚠️ 会话与工作区割裂 |
| **自然原生观感（无突兀马赛克）** | ✅ 自定义昵称 + ≤128px 头像 | ❌ 突兀的模糊遮挡块 | ✅ |
| **生效期间停止请求平台头像** | ✅ 零平台头像请求 | ❌ 真实头像仍会先加载 | ✅ |
| **保留真实余额、用量与所有会话** | ✅ 零影响 + 一键恢复真实显示 | ✅ | ❌ 需另行充值且丢历史 |
| **免重启实时切换与自动保存** | ✅ 停输 300ms 自动写入 | ❌ 每次手动重涂 | ❌ 反复登出登入 |

---

## 🚀 快速开始

> **还没装 DeepSeek Harness？** 在 Node.js 22 或 24 下运行 `npx @deepseek-ai/dsh web` 启动 Web 工作台。请务必用 `dsh plugin add` 安装（`pnpm add` 不会启用插件）。Desktop 端请先完全退出应用再以 `--profile desktop` 安装。

### 方式 1：npm 包名直装（推荐，支持在 DSH 插件页查看版本与更新）
```bash
# 1. 按包名安装到 DeepSeek Harness（推荐带 scope，不带 scope 的 `local-display-identity` 也可安装）
dsh plugin --profile web add @sysusicily/local-display-identity

# 2. 启动 DSH Web（桌面端请重启 App）
dsh web
```
打开 **设置 → 展示身份**（位于「账号」之后），填写昵称与可选头像，打开「使用展示身份」即可立即生效。

### 方式 2：GitHub 直装（仓库已含预构建 `lib/`）
```bash
dsh plugin --profile web add github:sysusicily/local-display-identity
```

### 方式 3：DSH 图形界面零命令行安装
1. 在 DSH 左侧栏点击 **插件 → 添加插件**。
2. 输入 `@sysusicily/local-display-identity`（或 `local-display-identity` / `https://github.com/sysusicily/local-display-identity`）并点击 **安装**。
3. 前往 **设置 → 展示身份** 完成配置。

### 方式 4：从源码本地构建安装
```bash
git clone https://github.com/sysusicily/local-display-identity.git
cd local-display-identity
pnpm install && pnpm run build
dsh plugin --profile web add "$(pwd)"
```

---

## ⚙️ 行为细节与项目架构

- **默认开启**：安装后开关默认处于开启状态，填写非空昵称保存后即自动生效（昵称为空时仍展示真实平台资料）。
- **未登录状态**：侧栏保持未登录外观，设置分区仍可提前编辑好昵称与头像。
- **宿主同步**：直接替换当前页的已登录侧栏与账号卡；若宿主另行读取 `accountDisplayMask`，两边共用同一套昵称与头像（`engines.dsh: >=0.2.2-rc.5`）。

<details>
<summary><strong>🏗️ 目录结构、本地构建、卸载与收录进 dsh-market</strong></summary>

```text
local-display-identity/
├── src/
│   ├── shared/   # 昵称校验、头像正方形裁剪与大小限制、遮罩纯函数
│   ├── host/     # Cordis Host 入口与 profile 配置读写
│   └── client/   # 设置分区 UI、侧栏预览、页面遮罩挂载与双语文案
├── locale/       # 中英双语字典（zh.json / en.json）
├── tests/        # Vitest 单元测试与 React Testing Library 组件测试
└── scripts/      # publish-npm.sh, submit-market.sh
```

```bash
# 本地开发与打包（Node 22/24, pnpm 11）
pnpm test && pnpm run build && pnpm pack

# 卸载（立即恢复真实平台显示）
dsh plugin --profile <profile> remove @sysusicily/local-display-identity

# 一键发布到 npm（自动递增 patch 版本、类型检查、测试、构建，并同步推送带 scope 主包与无 scope 兼容包）
./scripts/publish-npm.sh

# 收录进 dsh-market（默认分类 identity；前置 gh auth login 并提交 lib/）
./scripts/submit-market.sh --dry-run
./scripts/submit-market.sh
```

</details>

---

## 🗺️ 路线图

- [x] 免重启本机昵称与 ≤128px 正方形头像遮罩（覆盖侧栏与账号卡）
- [x] 真实尺寸侧栏实时预览、300ms 自动保存与一键「恢复真实显示」
- [x] Desktop 与 Web 双端共用配置，生效期间零平台头像请求
- [ ] 侧栏/快捷命令一键切换演示隐私模式
- [ ] 支持保存多套展示身份预设（如「直播模式」「客户演示」）

查看 [open issues](https://github.com/sysusicily/local-display-identity/issues) 了解完整需求列表与讨论。

---

## 🤝 参与贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feat/amazing-feature`)
3. 运行 `pnpm test && pnpm run build`（同步提交更新后的 `lib/`）
4. 提交改动 (`git commit -m 'feat: add amazing feature'`)
5. 推送分支 (`git push origin feat/amazing-feature`) 并提 PR

---

## 📄 开源协议

本项目基于 [Apache License 2.0](./LICENSE) 开源。

---

<div align="center">
  如果 <strong>展示身份</strong> 让你录屏演示更安心，欢迎点一颗 ⭐️ Star 支持一下！
</div>
