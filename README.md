# Apps Hub — 官方页面托管仓库

本仓库通过 **GitHub Pages**（`main` 分支 `/docs` 目录）统一托管所有独立开发 App 的公开页面，包括：

- **营销网址（Marketing URL）**：`https://breezetwinesjade.github.io/apps/<app-slug>/`
- **技术支持网址（Support URL）**：`https://breezetwinesjade.github.io/apps/<app-slug>/support.html`
- **隐私政策网址（Privacy Policy URL）**：`https://breezetwinesjade.github.io/apps/<app-slug>/privacy.html`

## 目录结构

```text
apps/
├── README.md                         # 本说明文档（不发布到线上）
├── templates/                        # 新 App 标准网页模板（不发布到线上）
│   └── app-template/
│       ├── index.html                # 营销页模板
│       ├── support.html              # 技术支持页模板
│       └── privacy.html              # 隐私政策页模板
└── docs/                             # GitHub Pages 线上发布根目录
    ├── .nojekyll                     # 禁用 Jekyll，原样发布静态文件
    ├── index.html                    # 开发者全部应用总览页
    ├── assets/
    │   └── style.css                 # 所有应用共享的浅/深色自适应样式表
    └── invoice-assistant/            # 示例 / App 1：发票助手
        ├── index.html
        ├── support.html
        └── privacy.html
```

## 已上线应用清单

| 应用 | 目录 Slug | 营销网址 | 技术支持 | 隐私政策 |
| :--- | :--- | :--- | :--- | :--- |
| 发票助手（InvoiceAssistant） | `invoice-assistant` | [首页](https://breezetwinesjade.github.io/apps/invoice-assistant/) | [技术支持](https://breezetwinesjade.github.io/apps/invoice-assistant/support.html) | [隐私政策](https://breezetwinesjade.github.io/apps/invoice-assistant/privacy.html) |

## 如何新增一款 App（3 步）

1. **复制模板**：将 `templates/app-template/` 复制为 `docs/<new-app-slug>/`（建议使用全小写连字符命名，如 `habit-tracker`）。
2. **填写内容**：替换模板中的 `{{APP_NAME}}`、`{{APP_ENGLISH_NAME}}`、`{{APP_SUMMARY}}` 等占位内容；若该 App 需要独立的强调色，可在 `<head>` 内覆写 `--accent` CSS 变量，静态图片可放至 `docs/<new-app-slug>/assets/`。
3. **注册入口并推送**：在 `docs/index.html` 中新增一张应用卡片，提交并推送到 `main` 分支，约 1 分钟后自动生效。

## 开发者联系邮箱

- 统一技术支持与隐私联系邮箱：`820429016@qq.com`
