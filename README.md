<div align="center">
  <img src="./icon.svg" alt="Display Identity Logo" width="72" height="72" />
  <h1>Display Identity (<code>local-display-identity</code>)</h1>
  <p><strong>Mask your real name and avatar in DeepSeek Harness with a local nickname and picture — built for screen sharing, livestreams, and product demos without touching your account, balance, or sign-in state.</strong></p>

  <p>
    <a href="#-quick-start"><strong>Quick Start</strong></a> ·
    <a href="./README_CN.md">简体中文</a> ·
    <a href="https://github.com/sysusicily/local-display-identity/issues">Report Bug</a> ·
    <a href="https://github.com/sysusicily/local-display-identity/discussions">Discussions</a>
  </p>

  <p>
    <a href="https://github.com/sysusicily/local-display-identity/stargazers"><img src="https://img.shields.io/github/stars/sysusicily/local-display-identity?style=flat-square" alt="Stars" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-11654f?style=flat-square" alt="License: Apache-2.0" /></a>
    <a href="https://www.npmjs.com/package/@sysusicily/local-display-identity"><img src="https://img.shields.io/npm/v/@sysusicily/local-display-identity?style=flat-square&color=0f8a6c" alt="npm version" /></a>
    <img src="https://img.shields.io/badge/DSH-%3E%3D0.2.2--rc.5-3b5bdb?style=flat-square" alt="DSH >= 0.2.2-rc.5" />
    <img src="https://img.shields.io/badge/Zero_Restart-Live_Toggle-7c3aed?style=flat-square" alt="Zero Restart Live Toggle" />
  </p>
</div>

<div align="center">
  <img src="./assets/screenshots/en/01-settings-display-identity.png" alt="Display Identity — Settings Panel with Live Sidebar Preview" width="100%" />
</div>

---

## ✨ Why Display Identity?

Recording tutorials, presenting on Zoom, or streaming **DeepSeek Harness (DSH)** shouldn't leak your real name, phone number, or personal avatar. **Display Identity (`@sysusicily/local-display-identity`)** solves this cleanly:

- ⚡ **Live Zero-Restart Toggle**: Flip **Use display identity** under **Settings → Display identity** to mask both the sidebar account launcher and Settings account card instantly—shared across Desktop and Web.
- 🖼️ **Native Look, Not Ugly Blur Boxes**: Set any single-line nickname (1–32 chars, auto-saves 300ms after typing) and optional PNG/JPEG/WebP avatar (auto-cropped to ≤128px square) with a real-size sidebar preview (`44px` row, `24px` avatar, `14px` text).
- 🔒 **Zero Platform Avatar Requests**: While active, DSH stops fetching your real platform avatar and falls back to a neutral user icon (never your email/phone) if no picture is set.
- 💳 **Real Account Untouched**: Contact details, balance, usage, billing, sign-in state, and external **Account Info** pages stay 100% genuine. One click on **Restore real display** (or disabling/uninstalling) reverts everything immediately.

```mermaid
flowchart LR
    S["Settings → Display Identity<br/>Toggle · Nickname (1–32 chars) · Square Avatar (≤128px)"] --> P["Current DSH Profile<br/>Auto-save (300ms) · No plugin restart"]
    P --> UI1["Sidebar Account Launcher<br/>Expanded: Avatar + Nickname · Collapsed: Avatar only"]
    P --> UI2["Settings Account Card<br/>Masked display · Zero platform avatar requests"]
    REAL["Real Account Data (Untouched)<br/>Balance · Usage · Billing · Sign-in · Platform Pages"] -. "Preserved 100%" .-> UI2
```

---

## 📸 Screenshots

<div align="center">
  <img src="./assets/screenshots/en/02-sidebar-masked.png" alt="Display Identity — Live Masked Sidebar Launcher" width="100%" />
  <p><sub><strong>Live Masked Sidebar Launcher</strong> — your local nickname and picture replace the bottom-left account launcher cleanly during screen shares and demos</sub></p>
</div>

---

## 📊 Comparison

| Capability | Display Identity | Browser Blur Extensions / DevTools | Switching to a Burner Account |
| :--- | :---: | :---: | :---: |
| **Works Natively on DSH Desktop & Web** | ✅ Shared profile config | ❌ Browser-only; breaks on reload | ⚠️ Separate workspaces |
| **Clean Native Look (No Blur Boxes)** | ✅ Custom nickname + crisp ≤128px avatar | ❌ Ugly blurred rectangles | ✅ |
| **Stops Platform Avatar Network Fetches** | ✅ Zero platform avatar requests | ❌ Real image still loads first | ✅ |
| **Keeps Real Balance, Usage & Sessions** | ✅ 100% unchanged + 1-click restore | ✅ | ❌ Re-top-up & lose history |
| **Zero-Restart Live Toggle & Auto-Save** | ✅ 300ms auto-save; instant UI switch | ❌ Manual re-apply | ❌ Sign out / sign in every time |

---

## 🚀 Quick Start

> **New to DeepSeek Harness?** Start Web with `npx @deepseek-ai/dsh web` (Node.js 22 or 24). Always install via `dsh plugin add` (not `pnpm add`). For Desktop, quit the app completely before installing with `--profile desktop`.

### Option 1: Install from npm (Recommended — supports version list & updates in DSH UI)
```bash
# 1. Install by package name into DeepSeek Harness (recommended with scope; unscoped `local-display-identity` also works)
dsh plugin --profile web add @sysusicily/local-display-identity

# 2. Launch DSH Web (or restart DSH Desktop)
dsh web
```
Open **Settings → Display identity** (right after **Account**), enter a nickname, optionally pick a picture, and switch **Use display identity** on.

### Option 2: Direct GitHub Install (prebuilt `lib/` included)
```bash
dsh plugin --profile web add github:sysusicily/local-display-identity
```

### Option 3: Zero-CLI Install via DSH UI
1. Open **Plugins → Add Plugin** in the DSH left sidebar.
2. Search/enter `@sysusicily/local-display-identity` (or `local-display-identity` / `https://github.com/sysusicily/local-display-identity`) and click **Install**.
3. Configure in **Settings → Display identity**.

### Option 4: From Source (Local Development)
```bash
git clone https://github.com/sysusicily/local-display-identity.git
cd local-display-identity
pnpm install && pnpm run build
dsh plugin --profile web add "$(pwd)"
```

---

## ⚙️ Behavior Details & Architecture

- **On by default**: Enabled out of the box and activates automatically as soon as a non-empty nickname is saved (while empty, DSH continues showing your normal platform profile).
- **Signed out**: Sidebar keeps its signed-out appearance while the Settings section stays editable ahead of time.
- **Host integration**: Updates the signed-in sidebar launcher and account card directly and exposes the same values via `accountDisplayMask` (`engines.dsh: >=0.2.2-rc.5`).

<details>
<summary><strong>🏗️ Project Structure, Local Build, Uninstall & Publishing</strong></summary>

```text
local-display-identity/
├── src/
│   ├── shared/   # Nickname validation, avatar square-crop/size limits & mask helpers
│   ├── host/     # Cordis Host entry & profile config persistence
│   └── client/   # Settings UI, live sidebar preview, DOM surface mask & i18n copy
├── locale/       # Bilingual en.json / zh.json dictionaries
├── tests/        # Vitest unit & React Testing Library component tests
└── scripts/      # publish-npm.sh, submit-market.sh
```

```bash
# Development & packing (Node 22/24, pnpm 11)
pnpm test && pnpm run build && pnpm pack

# Uninstall (reverts to real platform profile immediately)
dsh plugin --profile <profile> remove @sysusicily/local-display-identity

# Publish to npm (auto-bumps patch version, typechecks, tests, builds, and publishes both scoped & unscoped packages)
./scripts/publish-npm.sh

# Submit to dsh-market (category: identity; requires gh auth login & committed lib/)
./scripts/submit-market.sh --dry-run
./scripts/submit-market.sh
```

</details>

---

## 🗺️ Roadmap

- [x] Zero-restart local nickname & ≤128px square avatar mask for sidebar and account card
- [x] Live real-size sidebar preview, 300ms auto-save & 1-click **Restore real display**
- [x] Desktop & Web profile parity with zero platform avatar fetches while active
- [ ] Quick privacy-mode toggle shortcut in sidebar / command palette
- [ ] Multiple saved display presets (e.g. "Livestream", "Client Demo")

See the [open issues](https://github.com/sysusicily/local-display-identity/issues) for a full list of proposed features and known issues.

---

## 🤝 Contributing

Contributions are welcome and greatly appreciated!

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/amazing-feature`)
3. Run `pnpm test && pnpm run build` (commit updated `lib/` with source edits)
4. Commit your changes (`git commit -m 'feat: add amazing feature'`)
5. Push to the branch (`git push origin feat/amazing-feature`) and open a Pull Request

---

## 📄 License

Distributed under the [Apache License 2.0](./LICENSE).

---

<div align="center">
  If <strong>Display Identity</strong> keeps your screen shares stress-free, please consider giving it a ⭐️ on GitHub!
</div>
