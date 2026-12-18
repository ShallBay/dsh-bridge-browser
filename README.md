# dsh-bridge-browser

> 把**你正在用的 Chrome 标签页**变成 dsh（DeepSeek Harness）的手和眼：读取页面、点击、填表、选下拉、拖拽、滚动、导航、管理标签页——全程保留你的登录态、会话与 Cookie。

[![npm](https://img.shields.io/npm/v/@shallbay/dsh-bridge-browser.svg)](https://www.npmjs.com/package/@shallbay/dsh-bridge-browser)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 这是什么

一个 dsh 插件，由两半组成，装一次包就都有：

- **宿主半**：跑在 dsh 进程里，提供工具、会话与审批；通过带 token 的本机 WebSocket 与浏览器通信。
- **浏览器半**：随包分发的 Chrome MV3 扩展，在页面里执行动作，并把页面读成**结构化文本**交给模型（不是截图，也不需要视觉模型）。

模型看到的是"带编号的元素清单 + 正文 + 表单字段"，然后用编号或 CSS 选择器操作真实页面。

## 能做什么

### 读取页面

| 工具 | 作用 |
|---|---|
| `browser_snapshot` | 页面结构化快照：标题、URL、正文、带编号的可交互元素、表单字段；支持 `region` 只读某块、`delta` 只看变化、`query` 按文本/选择器定位 |
| `browser_get_text` | 读取整页或指定选择器范围内的纯文本 |
| `browser_screenshot` | 截取当前视口为图片（需要看图时用） |

### 操作页面

| 工具 | 作用 |
|---|---|
| `browser_click` | 按编号或选择器点击。派发完整的 pointer / mousedown / mouseup 序列，因此监听 `pointerdown` 的自定义下拉、菜单、需要"按下"的控件都能响应；支持双击、右键/中键、Alt/Ctrl/Meta/Shift |
| `browser_type` | 输入文本（兼容 React/Vue 受控组件），`replace` 清空重填，`mode=keystrokes` 逐字符触发联想/快捷键逻辑 |
| `browser_select` | 原生 `<select>` 选值：按 `value`、可见文本或 `optionIndex` 选中并派发 `input`+`change`；不带参数时列出所有选项 |
| `browser_drag` | 拖拽：按下 → 插值移动 → 释放，目标可以是元素或视口坐标（滑块、画布、拖选、监听 pointer 的排序列表） |
| `browser_press` | 按键：Enter / Tab / Escape / 方向键等，支持按住/松开与重复次数 |
| `browser_scroll` | 滚动 up / down / top / bottom；页面本身不能滚时自动找**内层可滚动容器**（聊天区、弹窗正文、表格），也可以直接指定元素；DOM 滚动无效时补发 wheel 事件触发懒加载 |

### 导航与标签页

| 工具 | 作用 |
|---|---|
| `browser_navigate` | 导航到 http(s) 网址，保留登录态 |
| `browser_open_tab` / `browser_list_tabs` / `browser_follow_tab` / `browser_close_tab` | 新开标签页、列出标签页、把控制目标切到某个标签页、关闭标签页 |
| `browser_back` / `browser_forward` / `browser_reload` | 浏览器历史与刷新 |
| `browser_wait` | 等待页面加载与渲染稳定（可选额外等待毫秒数） |

### 文件与剪贴板

| 工具 | 作用 |
|---|---|
| `browser_upload` | 给 `<input type=file>` 选择本地文件 |
| `browser_clipboard` | 真实剪贴板粘贴（纯文本或富 HTML） |

### 开发者工具（扩展支持时才注册）

| 工具 | 作用 |
|---|---|
| `browser_console_eval` / `browser_console_logs` | 在页面里执行表达式、读取控制台日志 |
| `browser_devtools_elements` / `browser_devtools_set_element_style` / `browser_devtools_set_element_attribute` | 查看元素与计算样式、修改样式与属性 |
| `browser_devtools_network` / `browser_devtools_list_requests` / `browser_devtools_get_request` / `browser_devtools_request_body` | 抓取网络请求、查看请求与响应体 |

### 1.2.0 新增

| 工具 | 作用 |
|---|---|
| `browser_click { text }` | 按**可见文本**点击，不依赖快照编号——老系统里没有语义的下拉选项、菜单项也能点 |
| `browser_hover` | 悬停：展开 hover 菜单、tooltip、悬浮卡片 |
| `browser_wait_for` | 条件等待：`selector`（visible/attached/hidden）、`text`、`url`（子串或 `/正则/`），任一满足即返回 |
| `browser_downloads` | 下载管理：`list` 看最近下载（状态、路径、大小），`wait` 等下一次下载完成——用于确认"生成并导出"真的落盘 |
| `browser_cookies` | 当前页 Cookie 读写（默认打码，写操作需审批） |
| `browser_storage` | localStorage / sessionStorage 读写（写操作需审批） |
| `browser_bridge_status` | 桥状态自检：扩展是否连接、版本、协商能力（是否支持 devtools）、快照预算 |

另外，点击/输入/按键前会做**可操作性预检**（隐藏元素直接报错而不是静默失败），索引因页面重渲染失效时会**自动重建一次索引再重试**。
## 安全与控制

- **写操作默认要你确认**：点击、输入、按键、导航等动作会在浏览器侧边栏等你批准；页面读取按需进行。
- **敏感字段永远打码**：密码与支付卡字段在快照里显示为 `••••`，其值不会离开页面。
- **只连本机**：桥是回环地址上的带 token WebSocket；扩展连接需要 token（本机 Chrome 扩展免 token，Firefox/远程需要）。
- **开发者工具组单独授权**：9 个 devtools 工具默认不出现，扩展报告支持后才注册，且每次调用单独审批。
- **一个活动连接**：桥同一时间只接受一个扩展连接。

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
dsh plugin --profile desktop remove @shallbay/dsh-bridge-browser
# 或
dsh plugin --profile web remove @shallbay/dsh-bridge-browser
```

卸载后顺带清理：

- 浏览器里已加载的扩展：`chrome://extensions` → 该扩展 → **移除**
- 固定扩展目录 `%USERPROFILE%\.dsh\browser-extension`（可选）

### 加载浏览器扩展（必做一次）

扩展随包发布在 `extension/` 目录，包内附带一键脚本：

```powershell
$pkg = Join-Path $HOME '.dsh\profiles\desktop\node_modules\@shallbay\dsh-bridge-browser'
powershell -ExecutionPolicy Bypass -File "$pkg\scripts\setup-extension.ps1"
```

脚本把扩展复制到 `%USERPROFILE%\.dsh\browser-extension`（旧版自动备份为 `.bak-<时间戳>`）并尝试打开 `chrome://extensions`。然后：**开发者模式 → 加载已解压的扩展程序 → 选择该目录**。

> 不要直接从 `node_modules` 里加载：那个路径会随 profile 切换或重装变化，Chrome 里的扩展会变成"已损坏"。

## 端口自动发现

桌面端从 0.2.1 起用 `--port 0` 启动，Web 端口每次可能不同。本插件用**发现信标**解决：

- 宿主在本机回环绑定 `43189–43198` 中第一个空闲端口，返回真实的 `ws://127.0.0.1:<端口>/ext/bridge`；
- 扩展启动时探测这 10 个信标端口，再回落到历史端口 `19387 / 3080 / 3081 / 3090 / 14389`；
- 所以**扩展里的"桥接地址"留空即可**，不需要固定端口。

桌面端「设置 → 通用」里的「浏览器桥地址」一行会显示当前地址，需要手动填写（比如 Firefox）时可复制。

## 从源码构建

需要 **Node `^22.19` 或 `>=24`**（`tsdown` 依赖现代 Node 内建模块）。

```powershell
npm install
npm run build        # 产物在 lib/
```

> 仓库包含插件半的 TypeScript 源码；`lib/` 与 `extension/` 都是构建产物，被 `.gitignore` 排除，以 npm 包 / Release tarball 的形式分发。

## 版本记录

| 版本 | 说明 |
|---|---|
| 1.0.0 | 首个 npm 版本 |
| 1.0.1 | 修正客户端 bundle 的插件 id（重复注册导致 web boot 失败） |
| 1.0.2 | 适配 DSH 0.2.x；修复 wire stream 的 peer 校验 |
| 1.0.3 | 回归修复：客户端 id 在重新构建时被覆盖 |
| 1.0.4 | 补齐 unary `invoke` 的 peer，修复 `session.list` / `settings.describe` 报错 |
| 1.0.5 | 仅元数据：补 `repository` / `homepage` / `bugs` |
| 1.0.6 | 同 1.0.5（1.0.5 首次发布被中断未生效，跳过该号） |
| 1.1.0 | 指针序列点击、upload/clipboard/devtools、发现信标；新增 `browser_select` / `browser_drag`；滚动支持内层容器与 wheel 兜底；扩展版本与插件统一；Chrome 最低 124 |
| 1.1.1 | 扩展面板的 GitHub 链接、检查更新源、更新与卸载命令指向本仓库与 npm |
| 1.2.0 | 新增 rowser_click { text }、rowser_hover、rowser_wait_for、rowser_downloads、rowser_cookies、rowser_storage、rowser_bridge_status；可操作性预检与索引失效自愈 |
| 1.2.1 | npm 包描述改为纯功能描述；扩展版本同步为 1.2.1 |
| 1.2.2 | 修复设置面板客户端脚本的中文文案编码损坏（导致 DSH 0.3.x 下插件页报 client-modules: loaded without registering）；恢复正确的 UTF-8 文案 |
| 1.3.0 | 兼容 DSH 0.3：桥的 WebSocket 改由发现信标（43189–43198）自己提供，不再依赖 webserver 的 upgrade 路由（0.3 用 Host/Origin 凭证栅栏拦下了 chrome-extension 来源）；/ext/bridge-config 配置路由改为匿名（不含秘密） |

## 已知限制

- 桌面端与 `dsh web` 不能同时运行；桥只接受一个活动扩展连接。
- `browser_drag` 使用合成 pointer 事件：对 JS 驱动的拖拽有效，**原生 HTML5 drag-and-drop 不响应**。
- 自定义（非原生）下拉：用 `browser_click` 打开后要重新 `browser_snapshot` 才能拿到选项编号；选项在 closed shadow DOM 里时读不到。
- Chrome 需 **124+**；Firefox 需 140+，且必须手动填写 `~/.dsh/ext-bridge-token`。
- 受保护页面（扩展商店、`chrome://` 等）只能读标签页元数据，不能操作 DOM。

## 许可

- 许可证：**MIT**，见 [LICENSE](LICENSE)。
- 第三方代码归属与改动清单见 [NOTICE.md](NOTICE.md)。

## 目录结构

```
src/                TypeScript 源码（插件、协议、工具、发现信标、远程 Host 适配）
locale/             客户端 UI 文案
icon.svg            插件图标
scripts/            setup-extension.ps1（复制扩展并打开 chrome://extensions）
cordis.patch.yml    插件 bundle patch（注册 bridge-browser 行）
tsconfig.json       TS 配置
tsdown.config.ts    打包配置
NOTICE.md           第三方声明与改动清单
```
