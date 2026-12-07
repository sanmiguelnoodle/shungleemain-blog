---
title: "快速開始：把部落格部署到 Cloudflare Pages"
description: "把這個 Hugo 部落格推上 GitHub，再用 Cloudflare Pages 自動建置、綁上自己的網域。"
date: 2026-04-09
lastmod: 2026-12-07
weight: 1
categories:
    - Tutorial
tags:
    - Hugo
    - 入門
    - 部署
    - Cloudflare Pages
---

## 歡迎使用 Hugo Theme Stack Starter

這是一個基於 **Hugo Theme Stack v4** 的開箱即用部落格範本，內建美化增強、雙語支援，部署用 Cloudflare Pages，**推上 GitHub 就會自動建置、自動上線**。

---

## 方式一：部署到 Cloudflare Pages（推薦）

### 第 1 步：把專案推上 GitHub

1. 在 GitHub 建立一個儲存庫，例如 `shungleemain-blog`
2. 把專案推上去：

```bash
git clone https://github.com/你的使用者名稱/shungleemain-blog.git
cd shungleemain-blog
# 把專案檔案複製進來
git add .
git commit -m "Initial commit"
git push
```

### 第 2 步：Cloudflare Pages 接 GitHub

1. 進 Cloudflare 後台 → Workers & Pages → Create → Pages → Connect to Git，選 `shungleemain-blog` 這個儲存庫
2. 設定這樣填：

| 設定 | 值 |
|------|------|
| Production branch | `main` |
| Framework preset | Hugo |
| Build command | `hugo --gc --minify` |
| Build output directory | `public` |

3. 環境變數一定要加這兩個：

| 變數 | 值 |
|------|------|
| `HUGO_VERSION` | `0.157.0` |
| `GO_VERSION` | `1.25.5` |

Cloudflare 預設的 Hugo 是 0.147.7、Go 是 1.24.3，都太舊，佈景主題要新版才跑得動。

4. 按 Save and Deploy，等一下就會拿到 `https://shungleemain-blog.pages.dev`，先確認站長這樣是正常的。

### 第 3 步：綁自己的網域

1. 在 Pages 專案裡點 Custom domains → Set up a custom domain，輸入你的網址，例如 `blog.shungleemain.com`
2. DNS 在 Cloudflare 的話，它會自動幫你加紀錄；如果 DNS 不在 Cloudflare，就去你的 DNS 商加一筆 CNAME 指到 `shungleemain-blog.pages.dev`
3. HTTPS 憑證 Cloudflare 會自動發

### 第 4 步：改 baseurl 再推一次

`config/_default/config.toml` 裡的 `baseurl` 改成你的網域：

```toml
baseurl = "https://blog.shungleemain.com/"
```

在 `config/_default/languages.toml` 的 `[zh-tw]` 下修改 `title`。如需發佈英文版，在 `[en]` 下設定 `disabled = false` 並修改英文站名。

改完推上去，Cloudflare 會自動重建。之後寫文章也一樣：任何一次推送都會觸發自動建置，一兩分鐘後就上線。

---

## 方式二：本地開發

如果你想在本地預覽和編寫：

安裝與自動部署相同的工具，並把可執行檔案加入 PATH：Hugo Extended [0.157.0](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)、Go [1.25.5](https://go.dev/dl/#go1.25.5)。

```sh
hugo version
go version
```

### 複製並執行

```bash
git clone https://github.com/你的使用者名稱/shungleemain-blog.git
cd shungleemain-blog
hugo server
```

造訪 `http://localhost:1313` 即可預覽。

---

## 基本設定說明

所有設定檔案在 `config/_default/` 目錄下：

| 檔案 | 作用 |
|------|------|
| `config.toml` | 網域名稱、預設語言 |
| `languages.toml` | 繁體中文和英文站名與語言設定 |
| `params.toml` | 佈景主題引數（留言、首頁版面等） |
| `params.zh-tw.toml` | 繁體中文專屬引數（大頭貼、副標題） |
| `menu.zh-tw.toml` | 繁體中文導覽選單 |

### 必須修改的設定

**1. 網站網域名稱** (`config.toml`)：
```toml
baseurl = "https://你的網域名稱/"
```

**2. 你的大頭貼和介紹** (`params.zh-tw.toml`)：
```toml
[sidebar]
    subtitle = "你的個人簽名"
    avatar   = "img/avatar.jpg"  # 替換 assets/img/avatar.jpg
```

**3. 運作時間** (`params.toml`)：
```toml
[footer]
    launchDate = "2026-12-07"  # 部落格架站日期
```

---

## 目錄結構

```
shungleemain-blog/
├── assets/scss/          # 樣式訂製
│   ├── custom.scss       # 顏色、全域樣式
│   └── partials/custom-components/  # 元件樣式
├── config/_default/      # 所有設定檔案
├── content/
│   └── post/             # 部落格文章（在這裡寫作）
├── layouts/              # 自訂版面和 Shortcodes
└── static/               # 靜態資源（圖片等）
```

---

## 下一步

- 📖 [**佈景主題美化介紹**](/post/theme-customization/) — 瞭解本範本做了哪些改動
- 💬 [**設定 Waline 留言**](/post/waline-setup/) — 為部落格新增留言功能
- ✏️ [**開始寫第一篇部落格**](/post/start-writing/) — 學習 Markdown 和多語言寫作

祝你寫作愉快！🎉
