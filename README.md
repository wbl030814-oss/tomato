# トマトの集中タイマー

一个可以在手机上安装的网页小程序（PWA）。

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 全部页面、样式和程序（所有代码都在这一个文件里） |
| `manifest.json` | 「添加到主屏幕」用的 App 名称、图标、颜色 |
| `sw.js` | 让 App 没有网络时也能打开 |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | 主屏幕图标 |

## 发布到网上（任选一种）

### 方法 A：Netlify Drop（最简单，免费，不用写命令）
1. 电脑浏览器打开 https://app.netlify.com/drop
2. 把整个 `tomato-app` 文件夹拖进去
3. 几秒后会得到一个 `https://xxxx.netlify.app` 的网址
4. 注册登录后可以把网址改成自己喜欢的名字

### 方法 B：GitHub Pages（免费，适合以后持续修改）
1. 在 GitHub 新建一个仓库，例如 `tomato`
2. 把这个文件夹里的所有文件上传到仓库根目录
3. 打开仓库的 Settings → Pages，Source 选 `main` 分支、`/ (root)`，保存
4. 约 1 分钟后网址为 `https://你的用户名.github.io/tomato/`

## 安装到手机

- **iPhone（Safari）**：打开网址 → 分享按钮 → 「添加到主屏幕」
- **Android（Chrome）**：打开网址 → 右上角菜单 → 「安装应用」或「添加到主屏幕」

安装后从主屏幕打开是全屏的，没有浏览器地址栏。

## 修改提示

- **卡片的名称和颜色**：在 `index.html` 里搜索 `const CATS`
- **反馈文字**：搜索 `const FB`
- **示例日程**：搜索 `function seed`
- **改完重新上传后手机上没变化**：把 `sw.js` 第 2 行的 `tomato-v1` 改成 `tomato-v2`（每次改都加 1），再重新上传

## 注意

- 记录保存在每台手机自己的浏览器里，不会同步到其他设备。
- 在电脑上直接双击 `index.html` 也能打开预览，但离线功能和「安装」只在 https 网址上生效。
