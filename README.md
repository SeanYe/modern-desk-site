# Modern Desk — 站点发布源

本仓库是 Modern Desk 的**发布产物仓库**：只包含构建后的静态文件，不包含源码。

- 线上地址：https://seanye.github.io/modern-desk-site/
- 源码仓库：私有仓库 `SeanYe/3d-blog`，不对外公开
- 内容：Three.js 3D 场景首页 + 静态内容页（`/about/`、`/articles/`、`/projects/`）

## 分支约定

| 分支 | 内容 |
|---|---|
| `main` | 本说明文件 |
| `gh-pages` | 构建产物，由 GitHub Pages 托管 |

## 怎么更新

发布由源码仓库里的脚本完成：**本地构建 → 推送 `gh-pages` 分支**，不经过 CI。

```bash
cd <源码仓库>/modern-desk
node scripts/publish-pages.mjs --remote pages
```

脚本会按仓库 slug 推导路径前缀（`/modern-desk-site/`）和站点地址，产物在临时目录暂存后推送；`gh-pages` 分支会被整体覆盖。

## 许可

代码与内容的许可见源码仓库。站点引用的外部视觉资产来源与许可义务记录在源码仓库的 `modern-desk/reference/SOURCES.md`。
