# AI 三合一快捷启动台（PWA 独立版）

这是一个零依赖、无需任何 API Key 的静态 PWA 网页应用。部署到任意 HTTPS 静态托管后，即可在 Android Chrome 中直接「安装应用」，像原生 App 一样独立启动并离线打开。

## 包含文件

- `index.html`：主页面与全部样式、脚本
- `manifest.json`：PWA 应用清单（独立全屏模式、名称、主题色与图标）
- `sw.js`：Service Worker 离线缓存脚本
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` / `icon.svg`：应用桌面图标

## 部署方法（任选其一，约 1 分钟）

### 方法一：Netlify Drop（最简单，推荐）
1. 解压本压缩包，得到包含 `index.html`、`manifest.json`、`sw.js` 与图标的文件夹。
2. 电脑浏览器打开 `https://app.netlify.com/drop`。
3. 将整个解压后的文件夹直接拖进页面上传区。
4. 等待几秒后会生成一个 `https://xxx.netlify.app` 的免费 HTTPS 链接。

### 方法二：GitHub Pages
1. 在 GitHub 新建一个公开仓库（例如 `ai-launcher`）。
2. 将解压后的所有文件上传到仓库根目录并提交。
3. 进入仓库 **Settings → Pages**，在 Branch 下拉中选择 `main`（根目录 `/`），点击 Save。
4. 约 1 分钟后即可访问 `https://你的用户名.github.io/ai-launcher/`。

## 在 Android 手机上安装为独立应用

1. 用手机 **Chrome** 打开你部署好的 `https://...` 链接。
2. 点击页面顶部的 **「安装到桌面」** 按钮（或点击右上角菜单 `⋮` → **「安装应用」 / 「添加到主屏幕」**）。
3. 确认安装后，桌面上会出现独立的「AI 启动台」图标，点击即可全屏独立运行，不再经过聊天界面，且支持离线打开编辑区与模板。

## 隐私与数据说明

- 所有自定义模板、历史记录与收藏均仅保存在本机浏览器的 `localStorage` 中。
- 不含任何外部统计代码、广告或 API 请求。
- **未装跳官网开关（Android / 桌面端）**：快速启动区右侧配有「未装跳官网」开关（默认关闭，状态记忆在 `localStorage`）。Android 上两种状态都会先尝试通过 `intent://` 唤起对应原生 App，并提前将提示词复制到剪贴板：
  - **开启（未装跳官网）**：若未安装 App，回退到官网介绍页（ChatGPT `https://openai.com/chatgpt/`、Grok `https://x.ai/grok`、Gemini `https://gemini.google/`）；非 Android 设备直接打开官网。
  - **关闭（未装跳网页）**：若未安装 App，回退到网页对话版（ChatGPT / Grok 支持 `?q=` 预填，Gemini 打开 `https://gemini.google.com/app`）；非 Android 设备直接打开网页对话版。
- 更新代码后，新增 **「并行验收」** 模式（顶部双标签切换，内含 **「API 自动并行」** 与 **「免 Key 手动验收」** 两种子模式）：
  - 支持在「API 配置」中本地填写 OpenAI / xAI Grok / Google Gemini 的 API Key、模型名称与可选自定义 Base URL（Key 仅存于本机 `localStorage`，不上传第三方服务器）。
  - 可分别或一键并行运行三路任务（`Promise.allSettled`），对结果标记「通过 / 待修改 / 重跑 / 复制结果」，并一键导出 Markdown 汇总验收报告；无 Key 或遇到跨域限制时可随时「复制并跳 App」。
- 更新代码后，免 Key 手动验收新增 **「全部运行」顺次接力队列**（附「同题同步三家」与「重置本轮」）：自动按序复制并唤起各 App，切回本页后顶部吸顶引导栏可一键「粘贴结果并跳下一个 / 完成本轮」，并高亮「一键汇总导出」Markdown 报告。
- 更新代码后，本版（v8）已修复 Android `intent://` 同步手势激活问题（不再 `await` 剪贴板后再跳转，并补齐 `action=android.intent.action.VIEW;category=android.intent.category.BROWSABLE;`），将 `sw.js` 中的 `CACHE_NAME` 升级为 `ai-launcher-pwa-v8`，重新部署后手机端下次联网打开会自动更新缓存。
- 本版（v9）新增 Windows 桌面端识别与响应式布局：窄屏使用单列、桌面宽屏使用更宽的内容区和模板网格，并允许 PWA 窗口以桌面适配模式运行。Edge 或 Chrome 安装后可在 Windows「开始」菜单或桌面中独立启动。
