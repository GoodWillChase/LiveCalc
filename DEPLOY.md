# 部署到 iPhone 与后续版本更新

本应用是**纯静态单页 PWA**，没有构建步骤、没有后端、没有依赖。部署的本质就是把 `index.html`、`manifest.webmanifest`、`sw.js` 三个文件放到一个 **HTTPS 静态托管**上，然后用 Safari「添加到主屏幕」一次。

## 当前线上地址（已部署）

- **仓库**：`https://github.com/GoodWillChase/LiveCalc`（public，main 分支根目录）
- **访问地址**：`https://goodwillchase.github.io/LiveCalc/`（**区分大小写**，必须大写 `L` 和 `C`）
- **iPhone 添加主屏**：Safari 打开上面地址 → 分享 → 添加到主屏幕，命名「结单」
- **以后更新（一条命令）**：在 `/Users/zhang/code/Calc` 下执行

  ```bash
  git add -A && git commit -m "更新描述" && git push
  ```

  发版前记得按下面第四节递增 `APP_VER` 与 `sw.js` 的 `CACHE`。本地调研文档已写进 `.gitignore`，`git add -A` 不会把它们推上去。

> **2026-12-31 改名提醒**：远端仓库由 `calc-jiedan` 改名为 `LiveCalc`，线上地址随之变为 `https://goodwillchase.github.io/LiveCalc/`。旧地址已 404，原主屏图标需删除后重新添加；由于域名路径变了，IndexedDB 属于不同 origin，旧地址下未导出的账本不会自动出现在新地址里（若旧地址下有真实数据，可先临时恢复旧仓库导出再迁移）。

## 一、最省事且最好更新的方案：GitHub Pages

适合：已经有 GitHub 账号（或愿意注册），以后改完代码一条 `git push` 就更新，永久免费 HTTPS。

### 首次部署（约 2 分钟）

在 `/Users/zhang/code/Calc` 下执行：

```bash
git init
git add index.html manifest.webmanifest sw.js README.md DEPLOY.md
git commit -m "结单计算器 demo"
gh auth login                      # 已登录可跳过
gh repo create LiveCalc --public --source=. --remote=origin --push
```

然后打开 GitHub 仓库 → **Settings → Pages → Build and deployment**：
- Source：`Deploy from a branch`
- Branch：`main` / `/(root)` → Save

等约 1 分钟，访问 `https://<你的用户名>.github.io/LiveCalc/` 确认能打开。

> 若不想把源码公开，可建私有仓库 + GitHub Pro，或改用下面 Cloudflare Pages 方案（私有仓库也能免费部署）。

### 以后每次更新（一条命令）

```bash
git add -A && git commit -m "更新描述" && git push
```

Push 后约 30–60 秒生效。**iPhone 不需要重装**：从主屏图标打开就是新版（在线时 Service Worker 网络优先取新文件）。

## 二、备选：Cloudflare Pages（一条命令直传，无需 git）

适合：不想建仓库、想要更快生效、或不方便公开源码。

```bash
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name=jiedan
```

首次会提示创建项目，拿到形如 `https://jiedan.pages.dev` 的地址。以后每次改完文件，重复最后一条命令即可（秒级生效）。注意部署目录里不要混进无关大文件，可以只传三个必要文件：

```bash
wrangler pages deploy ./ --project-name=jiedan --commit-dirty=true
```

也可以直接在 Cloudflare Dashboard → Workers & Pages → Create → Pages → Direct Upload 拖拽上传。

## 三、iPhone 上只需做一次

1. Safari 打开上面的 HTTPS 地址（**不要**用 `http://局域网IP`，iOS 非 HTTPS 不注册 Service Worker，也不能正常主屏运行）
2. 点底部 **分享** → **添加到主屏幕** → 命名「结单」→ 添加
3. 以后从主屏图标启动，全屏、无 Safari 地址栏、离线也能开

只添加一次即可，之后版本更新不会让图标失效。

## 四、发版清单（保证更新立刻生效、数据不丢）

改完代码后，按顺序检查：

1. 改 [index.html](./index.html) 顶部的 `APP_VER`（如 `"2026.12.30"` → `"2026.12.31"`）——设置页底部会显示版本号，方便在 iPhone 上确认是不是新版
2. 同步递增 [sw.js](./sw.js) 的 `CACHE`（如 `jiedan-shell-20261230` → `jiedan-shell-20261231`）——激活时自动删除旧缓存
3. 重新生成 `preview.png`（可选）
4. `git add -A && git commit -m "..." && git push`（或 `wrangler pages deploy`）
5. 在 iPhone 上**完全关闭主屏 App 再重开一次**（iOS 主屏 Web App 有时会保留上一个页面快照，重开确保拿到新版），到「设置」底部核对版本号

### 不用重新「添加到主屏幕」

主屏图标只是指向同一个 HTTPS 地址的快捷方式，数据按 **域名（origin）** 存在 IndexedDB 里。只要地址不变，更新后**无需刷新 Safari、也无需重新添加图标**：

- 正常情况：推完代码后，把主屏 App 从后台上划关闭，再打开就是新版（Service Worker 是网络优先，且每次发版 `CACHE` 递增会自动清旧缓存）
- 若 iOS 仍显示旧快照：用 Safari 打开同一地址刷新一次（这**不会**影响主屏图标，也不用重新添加），然后回到主屏 App 看设置页版本号
- 只有**换了域名/路径/`start_url`**、**删了主屏图标**或**清了网站数据**，才需要重新添加；其中换 origin 会让本机账本读不到，所以地址一旦定下就不要改
- 离线时只能看到上次缓存的旧版，联网后重开即自动更新

**数据不丢的三条铁律**：
- **域名、路径、`manifest.webmanifest` 的 `id` 与 `start_url` 永远不变**。换了域名或改了 `start_url`，浏览器会视为另一个站点，IndexedDB 里的账本看起来就「没了」
- 不删主屏图标、不清 Safari 网站数据；真要清理前先导出账本
- 每次结完单仍然导出一次到 iCloud Drive（手动同步纪律，与部署方式无关）

## 五、为什么不建议其他方式

| 方式 | 问题 |
|---|---|
| 直接 AirDrop / 文件 App 传 `index.html` 到 iPhone | `file://` 是 opaque origin：Service Worker 不可用，IndexedDB 稳定性差，每次更新要重新传文件并重新找文件打开 |
| 局域网 `http://192.168.x.x:8000` | 非 HTTPS，不能「添加到主屏幕」为独立 Web App，也不注册 Service Worker |
| Xcode 侧载原生 App | 需要 Xcode + 免费签名 7 天过期；真 iCloud 自动同步还要付费 Apple Developer Program（¥688/年） |
| 自建服务器 + 域名 | 可行但多一层运维；若已有域名和 Nginx，把三个文件丢进静态目录即可，更新就是 `scp`/`rsync` |

## 六、快速排障

- **打开还是旧版**：先确认 HTTPS 正常、能联网；完全关闭主屏 App 重开；再检查 `sw.js` 的 `CACHE` 是否已递增。Safari 设置 → 清除历史记录与网站数据可强制重拉（会丢本机未导出账本，先备份）
- **提示「降级存储」**：说明不是 HTTPS 或 Service Worker 没注册；换到 HTTPS 托管并添加到主屏幕后消失
- **账本不见了**：九成是换了域名/路径或清了网站数据；先去 iCloud Drive 找导出的 `.txt`/`.md`，再用「设置 → 导入账本」读回
