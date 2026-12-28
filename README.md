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
- 更新代码后，只需修改 `sw.js` 中的 `CACHE_NAME`（如改为 `v2`），手机端下次联网时会自动更新缓存。
