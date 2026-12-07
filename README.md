# 生力麵的部落格 🍜

用 [Hugo](https://gohugo.io) + [Hugo Theme Stack v4](https://github.com/CaiJimmy/hugo-theme-stack) 架設的個人部落格，繁體中文（zh-TW）、台灣用語。

來源範本：[liu-houliang/hugo-stack-starter](https://github.com/liu-houliang/hugo-stack-starter)，已全部轉成繁體中文、改成生力麵的設定。

## 快速開始

### 本機預覽

先安裝工具（跟 GitHub Actions 部署用的一樣版本）：

- Hugo Extended **0.157.0**：Windows 用 `winget install Hugo.Hugo.Extended`
- Go **1.25.5**：https://go.dev/dl/

```bash
git clone https://github.com/sanmiguelnoodle/shungleemain-blog.git
cd shungleemain-blog
hugo server
```

打開 http://localhost:1313 預覽。

### 部署到 Cloudflare Pages

1. 在 GitHub 建立一個公開儲存庫 `shungleemain-blog`，把這個專案推上去
2. 進 Cloudflare 後台 → Workers & Pages → Create → Pages → Connect to Git，選 `shungleemain-blog`
3. 設定：Production branch `main`、Framework preset `Hugo`、Build command `hugo --gc --minify`、Build output directory `public`
4. 環境變數：`HUGO_VERSION` = `0.157.0`、`GO_VERSION` = `1.25.5`（Cloudflare 預設版本太舊，一定要加）
5. 按 Save and Deploy，拿到 `https://shungleemain-blog.pages.dev`
6. 在 Pages 專案的 Custom domains 綁自己的網域，例如 `blog.shungleemain.com`（DNS 在 Cloudflare 會自動加紀錄）

> 網址在 `config/_default/config.toml` 的 `baseurl`，目前是 `https://blog.shungleemain.com/`。換網域的話改這裡再推一次，Cloudflare 會自動重建。

## 寫文章

```bash
# 建立一篇繁體中文文章
hugo new content post/my-first-post/index.zh-tw.md
```

文章放在 `content/post/` 下，一個資料夾就是一篇文章，檔名固定是 `index.zh-tw.md`，裡面可以放封面圖和圖片。寫好後用 `hugo server -D` 預覽草稿，發佈時把 `draft` 改成 `false`。

範本內建的說明文章都在 `content/post/`：

| 文章 | 內容 |
|------|------|
| 哈囉，我是生力麵 | 第一篇文章 |
| 快速開始 | 範本部署 + 基本設定 |
| 佈景主題美化介紹 | 這個範本做了哪些改動 |
| 設定 Waline 留言區 | 幫部落格加留言功能 |
| 開始寫部落格 | Markdown 語法 + 多語言寫作 |
| 樣式自訂指南 | 改顏色、字型、元件樣式 |
| Shortcodes 使用指南 | 時間軸、標題分隔線等元件 |

## 常改的設定

| 改什麼 | 檔案 |
|--------|------|
| 部落格網址 | `config.toml` 的 `baseurl` |
| 繁體中文站名 | `config/_default/languages.toml` 的 `[zh-tw].title` |
| 副標題、大頭貼 | `config/_default/params.zh-tw.toml` 的 `[sidebar]`，大頭貼直接換掉 `assets/img/avatar.jpg` |
| 選單、GitHub 連結 | `config/_default/menu.zh-tw.toml` |
| 架站日期（頁尾運作天數） | `config/_default/params.toml` 的 `[footer].launchDate` |
| 留言功能 | `config/_default/params.toml` 的 `[comments]`，預設關閉，設定方式看「設定 Waline 留言區」那篇 |
| 英文版 | `config/_default/languages.toml` 的 `[en]` 把 `disabled` 改成 `false`，文章要另外寫 `index.en.md` |

## 目錄結構

```
shunglee-blog/
├── .github/workflows/    # GitHub Actions 自動部署（不用改）
├── assets/scss/          # 樣式自訂
├── config/_default/      # 所有設定檔
├── content/
│   └── post/             # 部落格文章（在這裡寫作）
├── layouts/              # 自訂版面和 Shortcodes
└── static/               # 靜態資源（圖片等）
```

## 授權

本專案採用 [GPL-3.0](LICENSE) 授權。
