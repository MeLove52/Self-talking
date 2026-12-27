---
title: 跨浏览器书签统一管理方案（floccus + GitHub）
created: 2026-12-27
tags:
  - 书签管理
  - 工具方案
  - floccus
  - GitHub
---

# 跨浏览器书签统一管理方案

> [!tip] 逐步操作
> 需要点到每个按钮的详细步骤，见 [[详细操作步骤]]。

> [!abstract] 一句话结论  
> 用开源扩展 **floccus** + **GitHub 私有仓库**：Edge / Firefox / Zen 全部指向同一份 `bookmarks.xbel`，双向同步增删；用 `来源/Edge`、`来源/Firefox`、`来源/Zen` 文件夹作为「来源 Tag」。零自建服务器、零开发。

> [!important] 同步后书签就在浏览器里
> floccus 同步的是**浏览器原生书签**，不是独立书签库。同步完成后，在 Edge「收藏夹」、Firefox「书签 / 书签库」、Zen 书签栏与书签库中直接可见、可搜索、可编辑、可删除；任一处改动回写 GitHub 并推送到另外两个浏览器。
> `manager.html` 是额外提供的网页端统一查看/增删入口，不是必须项。

## 两个入口，同一份数据

| 入口 | 位置 | 能做什么 | 来源 Tag |
| --- | --- | --- | --- |
| 浏览器原生书签（floccus） | Edge 收藏夹 / Firefox 书签库 / Zen 书签 | 在任意浏览器 `Ctrl+D`、整理、删除，自动双向同步 | `来源/<浏览器>` 文件夹，浏览器内直接可见 |
| 网页统一管理页 `manager.html` | 双击本地 HTML 打开 | 查看全部书签、搜索筛选、新增、删除、一键提交 GitHub | 自动识别当前浏览器并写入 `来源/<浏览器>` 标签 |

两条入口写同一份 GitHub 文件 `bookmarks.xbel`：网页端提交后 floccus 拉回三端原生书签；浏览器端改动后网页端重新加载即可看到。

## 架构

```mermaid
flowchart LR
    E[Edge · floccus] -->|HTTPS Git push/pull| G[GitHub 私有仓库<br/>bookmarks.xbel]
    F[Firefox · floccus] -->|HTTPS Git push/pull| G
    Z[Zen · floccus] -->|HTTPS Git push/pull| G
    M[manager.html 网页管理端] -->|Contents API 读写| G
    G -->|GitHub Actions 只读| I[BOOKMARKS.md 索引<br/>+ bookmarks.html 备份]
```

## 方案对比

| 方案                           | GitHub 存储      | Edge / Firefox / Zen                    | 双向同步含删除                    | 来源 Tag 实现                         | 活跃度与风险                                  |
| ---------------------------- | -------------- | --------------------------------------- | -------------------------- | --------------------------------- | --------------------------------------- |
| **floccus + Git over HTTPS** | 原生支持（私有仓库）     | Edge、Firefox 官方支持；Zen 兼容 Firefox 扩展，需实测 | 是（Merge 默认，首次合并不删除）        | 文件夹约定（稳定）或 XBEL `<tag>`（仅新版原生端支持） | 8.8k★，v5.15.0（2026-12-18），活跃            |
| Bookmarkora                  | 支持 GitHub Gist | Chrome、Firefox、Edge                     | 是（三方合并、防误删）                | 未见标签字段同步                          | 社区小（个位数~数十★），可作为备选                      |
| xBrowserSync                 | 否（自有 E2EE 服务）  | 有扩展                                     | 是，原生支持 tags + descriptions | 原生 Tag                            | 扩展停更于 2020，MV2 已被 Chrome/Edge 淘汰，不推荐新部署 |
| Linkwarden / Karakeep        | 否（需自托管）        | 通过 floccus 对接                           | 是，原生标签与备注                  | 原生 Tag                            | 需要额外服务器，不是纯 GitHub 方案                   |

> [!warning] 关于「备注 / Tag」的边界  
> 浏览器原生书签 API（`chrome.bookmarks` / `browser.bookmarks`）只有 **标题、URL、文件夹**，没有备注和标签字段。  
> floccus v5.15.0 更新日志中 `[native] feat: Add support for syncing tags for ... Git adapters` 的 `[native]` 指 **Android/iOS 原生 App**，浏览器扩展仍不保证读写 XBEL `<tag>`，旧客户端还会清空标签。  
> 因此**来源 Tag 用文件夹约定最稳妥**，不依赖标签字段。

## 前置准备

- [ ] 一个 GitHub 账号，新建一个 **Private** 空仓库，例如 `bookmarks-sync`
- [ ] GitHub Personal Access Token（经典 Token 勾 `repo`，或 Fine-grained Token 对该仓库勾 `Contents: Read and write`）
- [ ] 关闭各浏览器自带书签同步：Edge 的「个人资料同步-收藏夹」、Firefox Sync 的「书签」，以及其它书签同步扩展（避免重复条目）
- [ ] 在每个浏览器里新建一个专用书签文件夹，统一命名为 **`同步书签`**（不要直接同步整个「书签栏」）

## 第一步：初始化 GitHub 仓库

- [ ] 把本目录的 `bookmarks.xbel` 推到仓库根目录（分支 `main`）
  ```bash
  git init
  git add bookmarks.xbel scripts .github
  git commit -m "init bookmark hub"
  git branch -M main
  git remote add origin https://github.com/<你的用户名>/bookmarks-sync.git
  git push -u origin main
  ```
  文件里已预建 `来源/Edge`、`来源/Firefox`、`来源/Zen`、`未分类` 四个文件夹。
- [ ] 确认仓库为 Private：Git 后端**不提供端到端加密**，书签标题与 URL 在仓库中明文保存。

## 第二步：每个浏览器安装并配置 floccus

安装地址：

- [ ] Edge：[Edge Addons](https://microsoftedge.microsoft.com/addons/detail/gjkddcofhiifldbllobcamllmanombji)
- [ ] Firefox / Zen：[Mozilla Addons](https://addons.mozilla.org/en-US/firefox/addon/floccus/)
- [ ] 官方指南：[Sync via Git](https://floccus.org/guides/#sync-git)
- [ ] 点 floccus 图标 → 新建配置 → 选择 **Git over HTTPS**
- [ ] 仓库 URL：`https://github.com/<你的用户名>/bookmarks-sync.git`（必须用 HTTPS，不是 SSH）
- [ ] 用户名：GitHub 用户名；密码：**上一步的 Access Token**（填账号密码会报 401）
- [ ] 文件路径：`bookmarks.xbel`；格式：**XBEL（推荐）**；分支：`main`
- [ ] 本地同步文件夹：选刚建的 **`同步书签`**
- [ ] 同步策略：**Merge（默认，双向合并）**；触发方式：书签变更时 + 定时 15 分钟 + 启动时同步
- [ ] 在 Firefox 和 Zen 中重复上述步骤，**服务器参数完全一致**，本地同样选 `同步书签`
  - Zen 基于 Firefox，可直接安装 Firefox 版扩展；官方未单独列出 Zen，首次同步后请手动验证一次增删是否互通。

## 第三步：来源 Tag 约定（关键）

- [ ] 每个浏览器把「添加书签」默认文件夹设为自己的来源目录：

| 浏览器     | 新增书签保存位置              | 等价 Tag        |
| ------- | --------------------- | ------------- |
| Edge    | `同步书签 / 来源 / Edge`    | `#来源/Edge`    |
| Firefox | `同步书签 / 来源 / Firefox` | `#来源/Firefox` |
| Zen     | `同步书签 / 来源 / Zen`     | `#来源/Zen`     |

- [ ] 浏览器首次 `Ctrl+D` 时选一次对应文件夹，之后会记住该默认位置；也可在书签管理器里拖动改来源。
- [ ] 删除、改名、移动：在任一浏览器的 `同步书签` 内操作即可，floccus 会把变更提交到 GitHub，其余浏览器自动拉回。

> [!tip] 为什么不把浏览器名写进标题  
> 标题后缀（如 `标题 #Edge`）虽然通用，但会污染书签名称、无法按文件夹批量归类；文件夹方案在 GitHub 的 `bookmarks.xbel`、三个浏览器的书签管理器、生成的 Markdown 索引里都能保持一致。

## 第四步：同步验证

- [ ] Edge 里在 `来源/Edge` 新增一条测试书签 → 点 floccus「立即同步」→ 在 GitHub 仓库确认 `bookmarks.xbel` 多了一次 commit
- [ ] Firefox、Zen 分别同步 → 确认都能看到这条书签且在 `来源/Edge` 下
- [ ] 在 Zen 里删除这条书签并同步 → 确认 Edge、Firefox 也删除
- [ ] 确认三端 floccus 图标无报错角标

## 第五步（可选）：网页端统一管理入口 `manager.html`

单文件 HTML，直接用任意浏览器打开即可查看全部书签，并新增/删除后提交到 GitHub，再经 floccus 同步到三端原生书签。

- [ ] 双击打开 `manager.html`
- [ ] 填 Owner、Repo、分支 `main`、路径 `bookmarks.xbel`、Fine-grained PAT（该私有仓库 `Contents: Read and write`），点「保存配置到本机」→「加载书签」
- [ ] 按来源筛选 / 关键词搜索；新增时「来源 Tag」自动识别当前浏览器（Zen 请手动选 Zen）
- [ ] 点「提交到 GitHub」→ 各浏览器 floccus 自动拉取，书签立刻出现在各自原生书签管理器中
- [ ] 若提交报 409：说明 floccus 刚推送过新版本，点「重新加载」后再操作

> [!warning] Token 安全
> Token 只存在当前浏览器 `localStorage`，通过 GitHub Contents API 直接读写，不经任何第三方服务器；请勿在公用电脑使用。

## 第六步（可选）：GitHub 侧自动生成可读索引

本目录已附带 `scripts/xbel_to_md.py` 和 `.github/workflows/render-index.yml`：

- [ ] 推送全部文件到仓库后，Actions 会在 `bookmarks.xbel` 更新时自动生成 `BOOKMARKS.md`（Obsidian 语法，`#来源/Edge` 标签、按来源和文件夹分组）与 `bookmarks.html`（Netscape 备份），作为 Artifact 下载
- [ ] 本地手动生成：
  ```bash
  python scripts/xbel_to_md.py --xbel bookmarks.xbel --out-md BOOKMARKS.md --out-html bookmarks.html
  ```
- [ ] Actions **不向 main 分支回写文件**，只产出 Artifact，避免与 floccus 的 Git push 冲突。

## 第七步（可选）：自动打标扩展

安装步骤（开发者模式加载，未上架商店）：

- [ ] Edge / Chromium：把 `manifest.json` 作为扩展根目录加载（`edge://extensions` → 开发者模式 → 加载解压缩的扩展）
- [ ] Firefox / Zen：将 `manifest.firefox.json` 改名为 `manifest.json`（覆盖原文件），在 `about:debugging#/runtime/this-firefox` →「临时载入附加组件」中选 `manifest.json`；Zen 若支持从文件安装 XPI 也可先打包
- [ ] 点扩展图标，确认/选择本浏览器对应的来源 Tag（Zen 请手动选 `Zen`）
- [ ] 测试：在任意网页 `Ctrl+D` 收藏，检查是否自动进入 `同步书签/来源/<Tag>`

> [!caution] 使用限制  
> 自动移入基于 `bookmarks.onCreated` 与当前活动标签页 URL 匹配做启发式判断，无法 100% 区分「用户手动收藏」与「floccus 同步写入」。如出现误移动，优先退回第三步的文件夹默认设置。

## 注意事项与排错

- [!info] 并发与首次同步  
  首次同步是**合并**，不会删除任何一侧的书签；`Push up once` / `Pull down once` 会覆盖一侧且超过 20% 差异时触发安全阀。
- [!warning] 不要双向混用同步工具  
  Firefox Sync / Edge 收藏夹同步 / 其它书签扩展必须关闭，否则会产生重复文件夹。
- [!warning] 分支保护  
  `main` 不能设置禁止直接 push 的分支保护规则，否则 floccus 推送失败。
- [!question] 报 401  
  几乎都是把账号密码填进了 Token 框，重新生成 PAT 并只填 Token。
- [!question] 报 404 / 文件不存在  
  确认路径拼写（如 `personal/bookmarks.xbel` 时父目录必须已存在）。

## 参考来源

- floccus 官网与功能矩阵：<https://floccus.org/>
- floccus Git 同步指南（Token、路径、策略）：<https://floccus.org/guides/#sync-git>
- floccus GitHub 仓库：<https://github.com/floccusaddon/floccus>
- floccus v5.15.0 发布说明（tags 仅 `[native]`）：<https://github.com/floccusaddon/floccus/releases>
- floccus XBEL 标签元数据格式（`src/lib/serializers/Xbel.ts`）：<https://github.com/floccusaddon/floccus/blob/develop/src/lib/serializers/Xbel.ts>
- Zen Browser 官方中文站（Firefox 扩展兼容说明）：<https://www.zen-browser.cn/>
- xBrowserSync 停更讨论：<https://codeberg.org/librewolf/issues/issues/1943>
- xBrowserSync MV3 支持 Issue：<https://github.com/xbrowsersync/app/issues/486>
- 书签同步助手（WebDAV 备选）：<https://github.com/Yueby/bookmark-syncer>

## 关联笔记

|   |   |
| - | - |

- [[BOOKMARKS|自动生成的书签索引]]
