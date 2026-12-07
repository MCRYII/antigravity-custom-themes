# 🌈 Antigravity Custom Themes

为 [Google Antigravity](https://antigravity.google/) 打造的**即装即用深浅双模主题套件**（目前暂时只支持 Windows）。下载发行包后双击 `install.bat` 即可完成全部安装；顶栏单胶囊切换器毫秒级免刷新换主题，深浅外观 100% 交由客户端原生 Settings 控制并自动联动主题专属名称，重启自动恢复上次主题选择。

> 📦 本仓库的 GitHub 远端（`MCRYII/antigravity-custom-themes`）为主发行包与源码分发仓：全部主题样式与切换引擎均以 Token 化单文件形式内置于 `current.js` 中，开箱即用。

[![下载最新发行版 v2.3.7](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%E4%B8%8B%E8%BD%BD-v2.3.7%20%E6%9C%80%E6%96%B0%E5%8F%91%E8%A1%8C%E7%89%88-2EA043)](https://github.com/MCRYII/antigravity-custom-themes/releases/latest)

---

## ⚡ v2.3.7 核心修复

- **修复暗夜极光深色模式背景退化为浅色渐变的问题**：在 `tools/gen_dark_css.py` 的第 0 节替换逻辑中同步处理 `html[data-ag-custom-window-controls="true"]` 块，自动剥离深色主题 `mesh` 顶部 `34px` 硬色带并保留深色基底，防止新版自绘窗口控制按钮模式下深色主题误继承浅色母版的亮色背景渐变。

---

## ⚡ v2.3.6 核心修复

- **适配 Antigravity 新版自绘顶栏与窗口控制按钮**：`current.js` 检测到宿主启用 `window.electronNative.customWindowControls === true` 时，彻底跳过旧版 `setTitleBarOverlay` 劫持、强制着色及模态遮罩套色逻辑，并自动锚定新版顶部横条（`data-ag-custom-titlebar="true"`）同步透明化、前景色与卸除四色极光顶部 34px 硬色带，确保 Windows 本地窗口与 WSL 窗口顶栏均完整透出渐变且保护原生窗口控制按钮交互态；旧版/SSH 窗口继续保留兼容逻辑。
- **看图模态回归原版逻辑**：移除不透明实底遮罩覆盖与顶部居中悬浮胶囊坞改写，恢复原版半透明遮罩与右上角三个独立圆形按钮的原生位置，同时保留圆钮实体底色与底部缩放胶囊的高对比度主题配色。

---

## ⚡ v2.3.5 核心修复

- **修复 AI 操作内置浏览器时自定义主题遮挡网页内容的问题**：将第 1 节全屏渐变底漆由 `html` 迁移至 `html::before`（`z-index: -1`），并在 `current.js` 中实时追踪宿主三层栈 `[data-browser-hole]` 占位矩形，通过 `clip-path` 动态镂空背景层；同时为第 11.6 / 19.8 节含激活浏览器洞的容器保留透明豁免，确保 `WebContentsView` 降级到 `z=0`（AI 操作内置浏览器或浮层弹出）时网页内容清晰可见，且上方浮动提示条与四周主题渐变完全不受影响。

---

## ⚡ v2.3.4 核心修复

- **适配新版 Antigravity 客户端代码注入锚点**：`install.ps1` 升级为多版本锚点列表（优先匹配新版 `void loadHubWindowUrl(win, url, { skipBootstrapMint });`，同时向下兼容旧版 `void win.loadURL(url);`），修复客户端更新后安装时报「未找到代码注入锚点」的问题。
- **修复侧边栏终端残余转圈复发**：将 xterm 挂载后隐藏底层未卸载 loading 旋转图标的规则正式回填至 6 款浅色母版及深色变体第 19 节（并补齐独立终端标签页 `[data-testid="terminal-tab-surface"]` 选择器），彻底解决重编覆盖回退问题。
- **修复深色主题侧边栏独立视图（Swarm 等）被遮挡问题**：移除 6 款深色主题第 19 节残留的辅助面板分栏常态 `z-index: 30` 极光壁纸幕布，并与浅色母版第 19.8 节对齐（仅最大化态保留实色底漆），解决切换到深色自定义主题后右侧 Swarm 等侧边栏面板内容不可见的问题。


## 🚀 一键安装

1. 从 [**Releases · 最新发行版**](https://github.com/MCRYII/antigravity-custom-themes/releases/latest) 下载 `antigravity-custom-themes-v2.3.7.zip` 并解压到任意目录
2. **双击 `install.bat`**（需已安装官方 Antigravity；若客户端正在运行，脚本会提示自动关闭）
3. 启动 Antigravity，在 **Settings → Appearance** 中选择深浅外观，点击**顶栏胶囊按钮**切换主题，即刻生效

> 脚本会自动完成：备份原生 `app.asar` → 注入约 20 行主题加载钩子（含完整性校验重算与自检）→ 将主题引擎分发到客户端主题目录。全程无需手动操作。

---

## 🖼 主题展示（图片信息经过处理）

### 🌙 深色全景工作区（v2.2 暗夜极光双分屏）
顶栏单胶囊主题切换器与胶囊菜单、暗夜高对比毛玻璃聊天流、右侧集成终端与高亮 ANSI 色板：

![深色全景工作区](assets/preview-v2-dark.png)

### ☀️ 浅色全景工作区（六色极光浅色母版）
低饱和度护眼渐变，温润通透，适合日间沉浸心流编程：

![浅色全景工作区](assets/preview-v2-light.png)

### 🎨 6 款精调自研主题色板规范

| 主题名称 | 风格特色 | 浅色顶栏色带 | 深色顶栏色带 | 主调 Accent |
|---|---|---|---|---|
| **四色极光** (Gemini) | 经典四色极光渐变，灵动通透，低饱和护眼 | `#E9F0FE` | `#0F1626` | `#60A5FA` / `#4285F4` |
| **蔚蓝晴空** (Sky) | 宁静清澈天蓝色系，现代极简 | `#7EC8F6` | `#0B1929` | `#38BDF8` / `#0284C7` |
| **碧水青波** (Cyan) | 清新薄荷水波与碧青色，舒适护眼 | `#63D2C6` | `#091C1B` | `#2DD4BF` / `#0D9488` |
| **落霞暖橙** (Orange) | 暖阳落日晚霞，温和心流沉浸 | `#FFA066` | `#1F140E` | `#FB923C` / `#EA580C` |
| **丹霞绯红** (Red) | 优雅海棠柔粉绯红，高雅明亮 | `#F77E90` | `#211016` | `#FB7185` / `#E11D48` |
| **紫罗幽兰** (Purple) | 薰衣草紫罗兰柔光，清透幽雅 | `#A885F8` | `#181024` | `#C084FC` / `#8B5CF6` |
| **官方原版** (Stock) | 一键回归原生客户端；零覆盖样式注入，标题栏动态采样宿主原生变量（浅色兜底 `#FAFAFA` / 深色兜底 `#161616`） | 动态采样 | 动态采样 | 官方原生 |

---

## 🌙 深色模式（v2 双模架构）

6 款主题均内置完整的深色变体（暗夜极光 / 深海晴空 / 幽谷碧波 / 熔岩暮色 / 丝绒酒红 / 幻夜幽紫），在 `current.js` 中基于共享基础样式（`BASE_CSS`）、深色差异层（`DARK_DELTA_CSS`）与 12 套轻量 Token 变量表运行时动态拼接，共享虚拟列表吸顶契约与会话行渐隐遮罩。

- **原生外观总开关**：深浅外观 100% 由 Antigravity 官方 **Settings → Appearance** 控制；主题引擎只读宿主 `dark` / `theme-light` 类名决定注入浅色或深色变体，绝不在外壳增删类名，避免破坏内置设置面板与 Monaco 高亮。
- **动态专属名称联动**：宿主深浅状态变化时，顶栏胶囊标签与下拉菜单中的主题名称自动无刷新切换为深浅专属名（四色极光 ↔ 暗夜极光、蔚蓝晴空 ↔ 深海晴空、碧水青波 ↔ 幽谷碧波、落霞暖橙 ↔ 熔岩暮色、丹霞绯红 ↔ 丝绒酒红、紫罗幽兰 ↔ 幻夜幽紫、官方原版 ↔ 官方原版）。
- **官方原版**：保持 100% 零侵入——不注入任何覆盖样式，也不改写 `html` / `body` 的原生类名；标题栏由 `readCssVarHex()` 动态采样宿主原生 `--sidebar` / `--foreground`（深色兜底 `#161616` / `#CCCCCC`，浅色兜底 `#FAFAFA` / `#101010`），切换器按实际底色自动取高对比文字，不再出现过曝白字。真正的深浅外观仍由客户端原生设置控制。
- **回溯圆点 / 滑动条**：浅色 6 款与深色 6 款均使用同色系三段渐变（四色极光为蓝→紫→粉红，紫罗幽兰为雾紫→紫罗兰→深紫，其余四款零粉色），当前轮次与悬停态不再统一泛粉，深浅双模质感对称。

---

## 🔄 客户端更新后

Antigravity 自动更新会清空主题目录并还原 `app.asar`。更新完成后**重新运行一次 `install.bat`** 即可恢复（脚本幂等，安全无副作用）；安装器会同时检测到客户端版本升级，并把 `app.asar.stock-backup` 自动刷新为当前新版，避免日后卸载误还原旧版。

---

## 🗑 卸载

双击 `uninstall.bat`：先安全关闭 Antigravity 进程，再从备份还原原生 `app.asar` 并删除全部主题文件，重启客户端即恢复原版外观。若客户端已自动升级、当前 `app.asar` 不含主题钩子，脚本会跳过还原以避免降级，仅清理主题文件。

---

## 🔍 检查更新

双击 `检查更新.bat`：自动联网比对 GitHub 最新发行版。若有新版本，终端将输出更新摘要，并支持一键调起浏览器打开最新 Releases 下载页。

---

## 📁 文件结构

```text
├── install.bat       # 一键安装入口（双击运行）
├── uninstall.bat     # 一键卸载入口（双击运行）
├── 检查更新.bat      # 一键检查更新（双击运行）
├── install.ps1       # 核心管理脚本：安装 / 卸载 / 检查更新 / asar 原子替换与自愈
├── current.js        # 主题引擎（Token 化架构，内置 BASE_CSS + DARK_DELTA_CSS + 12 套变量表与切换器）
├── current.css       # 主题无关的通用兜底规则（官方原版看图胶囊结构等）
├── .github/          # CI 工作流（校验 JS 语法、脚本 CRLF/BOM 与基础文件完整性）
├── .gitattributes    # 跨平台换行符与二进制资源规范
├── .gitignore        # Git 忽略规则
├── LICENSE           # MIT 许可证
├── assets/           # 主题预览截图（preview-v2-dark.png / preview-v2-light.png）
└── README.md
```

---

## ❓ 常见问题

**安装后没有效果？**
完全退出 Antigravity（含托盘）后重新启动。主题在页面加载时注入，运行中的旧页面不会自动应用。

**切换主题后重启又变回默认？**
主题通过客户端原生持久化存储（`app_storage.json` 的 `custom-theme-id`）记忆，重启自动恢复。若遇到此问题请确认使用的是最新版 `current.js` 并重新运行 `install.bat`。深浅外观由官方 Settings → Appearance 独立记忆，不属于主题系统。

**可以只恢复原版吗？**
可以，在下拉菜单选择「官方原版」即可；若想彻底移除主题系统，运行 `uninstall.bat`。

---

## 📜 免责声明与安全性说明 (Disclaimer & Security)

> [!NOTE]
> 本套件由开源社区爱好者独立维护，旨在为 Antigravity 提供更护眼、高质感的视觉体验。

### 1. 软件从属声明 (Non-Affiliation)
- 本项目（`antigravity-custom-themes`）为**第三方个人开源项目**，与 Google、Google DeepMind 或 Google Antigravity 官方没有任何隶属、关联、授权或背书关系。
- 文档与界面中提及的“Google”、“Antigravity”、“Gemini”及相关商标与外观权，均归其各自所有者合法拥有。

### 2. 隐私与数据安全 (Privacy & Zero-Telemetry)
- **100% 纯本地运行**：本套件的所有主题样式（CSS）及配套脚本（JS）均仅在用户本地的 Electron 渲染层执行。
- **零网络外联**：代码不包含任何遥测（Telemetry）、埋点统计、外部 API 调用或网络外发逻辑。
- **零凭据接触**：套件绝不读取、拦截、代理或篡改用户的 Google 账号 Token、API 密钥、Cookies 或对话提示词（Prompt）。

### 3. 工作机制与使用须知 (Modding & Updates)
- 本套件通过在本地客户端的 `app.asar` 中注入只读样式引导钩子实现无刷新换肤。该行为属于客户端本地视觉美化（Client Modding）。
- 当 Antigravity 客户端执行静默自动更新时，官方安装器会自动全量覆盖并还原 `app.asar`，此属正常机制。更新后若想继续使用，重新运行一次 `install.bat` 即可。
- 本项目以 MIT 许可证及“现状（AS-IS）”形式提供，作者不对使用过程中因第三方软件更新或环境差异引发的任何直接或间接影响承担法律责任。

### 4. 无损还原保障 (Rollback Guarantee)
- 首次安装时，脚本已在客户端目录自动生成一份原始无损的 `app.asar.stock-backup` 原厂备份。
- 客户端静默升级后再次运行安装器时，脚本会比对哈希并自动把备份刷新为当前新版，确保卸载永远还原到「与客户端同版本」的原厂文件，而不是旧版。
- 若需要彻底移除本套件，可随时双击运行 `uninstall.bat`，系统将毫秒级完整还原原生客户端，不留任何残留。

---

## ⚙️ 工作原理（简述）

安装脚本在 `app.asar` 内 `dist/utils.js` 的窗口创建流程中注入一个 `dom-ready` 监听（只读不改任何业务代码），客户端每次加载页面时按 `resources/custom-theme` → `%APPDATA%\Antigravity\custom-theme` 顺序加载 `current.css` 与 `current.js`（运行时目录只需这两个文件；全部 6 浅 + 6 深主题样式均已 Token 化内置于 `current.js`）。主题引擎随后注入样式、挂载顶栏单胶囊主题切换器，并通过 `setTitleBarOverlay` 让原生标题栏与主题（深浅）底色像素级对齐。主题偏好写入客户端自带的键值存储（`app_storage.json`），与缩放级别等原生设置同库，跨重启可靠恢复。
