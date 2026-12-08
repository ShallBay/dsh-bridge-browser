# dsh-bridge-browser

> 让 dsh（DeepSeek Harness）直接操作**你正在用的 Chrome 标签页**：读取页面、点击、填表、选下拉、拖拽、滚动、导航、管理标签页，同时保留你的登录态、会话与 Cookie。

[![npm](https://img.shields.io/npm/v/@shallbay/dsh-bridge-browser.svg)](https://www.npmjs.com/package/@shallbay/dsh-bridge-browser)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 这是什么

本仓库是 dsh 的**浏览器桥插件**源码，npm 包名为 [`@shallbay/dsh-bridge-browser`](https://www.npmjs.com/package/@shallbay/dsh-bridge-browser)。

它是 [`@yuxianglin/dsh-bridge-browser`](https://github.com/omdsh-dev/dsh-browser)（作者 Yuxiang Lin）的**再打包版**：运行时逻辑来自上游 `main`，本仓库维护"让它能从 npm 安装、跑在 dsh Desktop 0.2.x 上、并补齐下拉/滚动/拖拽三类页面操作"所需的差异（详见 [NOTICE.md](NOTICE.md)）。

浏览器侧是一个随 npm 包分发的 **Chrome MV3 扩展**（构建产物，不在本仓库的 git 跟踪范围内）。

## 能力

| 工具 | 作用 |
|---|---|
| `browser_snapshot` | 结构化文本快照：标题 / URL / 正文 / 带编号的交互元素 / 表单字段 |
| `browser_click` | 按编号或选择器点击；派发完整 pointer/mousedown/mouseup 序列（自定义下拉、菜单、需要按下的控件才能响应），支持双击、右键、修饰键 |
| `browser_type` | 输入文本（兼容 React/Vue 受控组件），`replace` 可清空重填 |
| `browser_select` | **原生 `<select>` 选值**：按 `value` / 可见文本 / `optionIndex` 选中并派发 `input`+`change`；不带参数时列出所有选项 |
| `browser_drag` | **拖拽**：按下 → 插值移动 → 释放，可指定目标元素或视口坐标（适用于滑块、画布、拖选、监听 pointer 的排序列表） |
| `browser_press` | 按键（Enter / Tab / Escape / 方向键…） |
| `browser_scroll` | 滚动 up / down / top / bottom；**自动识别内层可滚动容器**（聊天区、弹窗正文、表格），DOM 滚动无效时补发 wheel 事件触发懒加载 |
| `browser_navigate` / `browser_open_tab` / `browser_back` / `browser_forward` / `browser_reload` | 导航 |
| `browser_list_tabs` / `browser_follow_tab` / `browser_close_tab` | 标签页枚举与绑定 |
| `browser_get_text` | 读取局部文本 / 懒加载内容 |
| `browser_wait` | 等待页面加载与渲染稳定 |
| `browser_upload` / `browser_clipboard` | 上传文件、真实剪贴板粘贴 |
| `browser_console_eval` / `browser_console_logs` / `browser_devtools_*` | 开发者工具组（元素、样式、网络请求），默认按需授权 |

页面以**纯文本**呈现（不截图），模型靠编号定位元素；密码与支付卡字段始终显示为 `••••`，其值不会离开页面。

## 安装

前提：已安装 dsh。桌面端请**先启动过一次**（这样 `profiles/desktop` 才会被初始化）。

```powershell
# 桌面端
dsh plugin --profile desktop add @shallbay/dsh-bridge-browser

# 或 web / CLI 端
dsh plugin --profile web add @shallbay/dsh-bridge-browser
```

装完**重启桌面端**（菜单 `Restart App and Host`）。

### 卸载

```powershell
# 桌面端
dsh plugin --profile desktop remove @shallbay/dsh-bridge-browser

# 或 web / CLI 端
dsh plugin --profile web remove @shallbay/dsh-bridge-browser
```

卸载后建议顺带清理：

- 残留目录 `~/.dsh/profiles/<profile>/node_modules/@shallbay/dsh-bridge-browser`
- 浏览器里已加载的扩展：`chrome://extensions` → 该扩展 → **移除**
- 固定扩展目录 `%USERPROFILE%\.dsh\browser-extension`（可选）

### 加载浏览器扩展（必做一次）

扩展随 npm 包发布在 `extension/` 目录，包内附带一键脚本：

```powershell
$pkg = Join-Path $HOME '.dsh\profiles\desktop\node_modules\@shallbay\dsh-bridge-browser'
powershell -ExecutionPolicy Bypass -File "$pkg\scripts\setup-extension.ps1"
```

脚本会把扩展复制到 `%USERPROFILE%\.dsh\browser-extension`（旧版自动备份为 `.bak-<时间戳>`）并尝试打开 `chrome://extensions`。
然后：**开发者模式 → 加载已解压的扩展程序 → 选择该目录**。

> 不要直接从 `node_modules` 里加载：那个路径会随 profile 切换 / 依赖重装而变化，Chrome 里的扩展会变成"已损坏"。

## 端口自动发现

DSH Desktop 0.2.1 起用 `--port 0` 启动，Web 端口每次启动都可能不同。本版本改用**发现信标**：

- 宿主插件在本机回环上绑定 `43189–43198` 中第一个空闲端口，返回真实的 `ws://127.0.0.1:<端口>/ext/bridge`；
- 扩展启动时探测这 10 个信标端口，再回落到历史端口 `19387 / 3080 / 3081 / 3090 / 14389`；
- 因此**扩展里的"桥接地址"留空即可**，不再需要固定桌面端端口。

> 旧版本（1.0.x）需要在 profile 的 `cordis.patch.yml` 里把 `webserver.port` 固定成 19387；升级到 1.1.0 后这一段可以删掉，插件会自行发现端口。桌面端设置 → 通用里的「浏览器桥地址」一行仍会显示当前地址，可复制给需要手动填写的场景。

## 从源码构建

需要 **Node `^22.19` 或 `>=24`**（`tsdown` 依赖现代 Node 内建模块）。

```powershell
npm install
npm run build        # 产物在 lib/
```

> `lib/` 与 `extension/` 都是构建产物，已被 `.gitignore` 排除。扩展源码在上游仓库的 `extensions/dsh-browser`，本包以构建产物形式分发。

## 与上游的差异

1. **包标识**：改为 `@shallbay/dsh-bridge-browser` 并去掉 `private`，使 `dsh plugin add` 能从 registry 解析。
2. **peerDependencies 放宽** 到 `>=0.2.0-0 <0.3.0`（上游为精确的 `0.2.2-rc.5`），整个 0.2.x 线可用。
3. **补齐三类页面操作**（本仓库独有）：`browser_select`、`browser_drag`，以及 `browser_scroll` 的内层容器 / wheel 兜底。
4. **历史端口兜底**：在扩展的历史探测端口里保留 `19387`，旧宿主仍在运行时可被发现。
5. **扩展随包分发**：`extension/` 与 `scripts/setup-extension.ps1` 一起发布。

## 版本记录

| 版本 | 说明 |
|---|---|
| 1.0.0 | 首个 npm 版本 |
| 1.0.1 | 修正客户端 bundle 的插件 id（重复注册导致 web boot 失败） |
| 1.0.2 | 基于上游 main 适配 DSH 0.2.x；修复 wire stream 的 peer 校验 |
| 1.0.3 | 回归修复：客户端 id（1.0.2 重新构建时被覆盖） |
| 1.0.4 | 补齐 unary `invoke` 的 peer —— 修复 `session.list` / `settings.describe` 报 `Cannot read properties of undefined` |
| 1.0.5 | 仅元数据：补 `repository` / `homepage` / `bugs` |
| 1.0.6 | 同 1.0.5（1.0.5 因首次发布被中断未生效，跳过） |
| 1.1.0 | 同步上游 0.1.7（指针序列点击、upload/clipboard/devtools、发现信标）；新增 `browser_select` / `browser_drag`；滚动支持内层容器与 wheel 兜底；**浏览器扩展版本与插件统一为 1.1.0**，Chrome 最低版本下调到 124 |
| 1.1.1 | 扩展界面的入口改为本项目：面板里的 GitHub 链接指向本仓库；检查更新读取本仓库 package.json 的版本，更新命令与卸载命令改为 dsh plugin 的 npm 命令 |

## 已知限制

- 桥只接受**一个**活动扩展连接；桌面端与 `dsh web` 不能同时运行。
- 点击、输入、导航等写操作默认需要在浏览器侧边栏确认；页面读取按需进行。
- `browser_drag` 使用合成 pointer 事件：对 JS 驱动的拖拽有效，**原生 HTML5 drag-and-drop 不响应**（需要真实浏览器输入，当前未接入 CDP 鼠标）。
- 自定义（非原生）下拉：用 `browser_click` 打开后必须重新 `browser_snapshot` 才能拿到选项编号；选项渲染在 closed shadow DOM 中时读不到。
- Chrome 需 124+（上游声明 125，本 repack 下调到 124，以便在未升级的 Chrome 上加载）；Firefox 需 140+ 且必须手动填写 `~/.dsh/ext-bridge-token`（`moz-extension://` 的 UUID 每次安装都不同，无法零配置）。
- 受保护页面（扩展商店、`chrome://` 等）只能读取标签页元数据，不能操作 DOM。

## 许可与归属

- 许可证：**MIT**，见 [LICENSE](LICENSE)。
- 上游项目：[omdsh-dev/dsh-browser](https://github.com/omdsh-dev/dsh-browser)，作者 **Yuxiang Lin**。
- 本仓库为再打包，运行时逻辑版权归上游作者所有；改动清单见 [NOTICE.md](NOTICE.md)。

## 目录结构

```
src/                TypeScript 源码（插件、协议、工具、发现信标、远程 Host 适配）
locale/             客户端 UI 文案
icon.svg            插件图标
scripts/            setup-extension.ps1（复制扩展并打开 chrome://extensions）
cordis.patch.yml    插件 bundle patch（注册 bridge-browser 行）
tsconfig.json       TS 配置
tsdown.config.ts    打包配置
NOTICE.md           上游归属与改动清单
```
