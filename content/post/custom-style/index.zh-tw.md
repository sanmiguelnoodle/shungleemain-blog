---
title: "樣式自訂指南"
description: "如何修改本範本的顏色、字型和各元件樣式，使部落格具有你的個人風格。"
date: 2026-04-13
lastmod: 2026-04-23
categories:
    - Tutorial
tags:
    - Hugo
    - SCSS
    - 樣式定製
---

本範本的樣式系統基於 SCSS，所有自訂樣式都在 `assets/scss/` 目錄下，**不需要修改佈景主題原始檔**。

---

## 修改佈景主題色

開啟 `assets/scss/custom.scss`，修改 `:root` 中的 CSS 變數：

```scss
:root {
    /* 淺色模式 */
    --accent-color: #1B365D;           /* 主色調：按鈕、連結、高亮 */
    --accent-color-darker: #202A44;    /* 主色調深色版：hover 狀態 */
    --accent-color-text: #FFF;         /* 主色調上的文字顏色 */
    --body-background: #f8f7f2;        /* 頁面背景 */
    --card-background: #fdfdfb;        /* 卡片背景 */
    --body-text-color: #2D3748;        /* 內文文字顏色 */

    &[data-scheme="dark"] {
        /* 深色模式覆寫 */
        --body-background: #101214;
        --card-background: #1c2128;
        /* ... */
    }
}
```

儲存後 Hugo 自動重新編譯，瀏覽器立即重新整理。

### 常用配色方案參考

**紫色系**：
```scss
--accent-color: #7C3AED;
--accent-color-darker: #6D28D9;
```

**綠色系**：
```scss
--accent-color: #059669;
--accent-color-darker: #047857;
```

**橙色系**：
```scss
--accent-color: #EA580C;
--accent-color-darker: #C2410C;
```

---

## 修改程式碼區塊樣式

程式碼區塊相關樣式在 `assets/scss/partials/custom-components/_code.scss`。

### 關閉 Mac 風格頂端列

如果不喜歡 macOS 三色圓點，註解掉以下程式碼：

```scss
/* 註解掉這個 before 偽元素即可關閉頂端列 */
/*
.article-content .highlight:before {
    ...
}
*/
```

### 修改收合閾值

在 `_code.scss` 和 `layouts/_partials/footer/custom.html` 中，將 `600` 改為你想要的畫素值：

```scss
/* _code.scss */
&.collapsed {
    max-height: 400px;  /* 改為你想要的高度 */
}
```

```js
/* custom.html 中的 JS */
const MAX_HEIGHT = 400;  /* 與 CSS 保持一致 */
```

---

## 新增自訂字型

在 `assets/scss/custom.scss` 中新增 Google Fonts 並設定字型：

```scss
/* 引入字型 */
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&display=swap');

/* 套用到內文 */
body {
    font-family: 'Noto Serif TC', serif;
}

/* 套用到文章內容 */
.article-content {
    font-family: 'Noto Serif TC', serif;
    line-height: 1.9;
}
```

> **注意**：在台灣造訪 Google Fonts 通常沒問題；如果字型載入較慢，可以考慮使用 jsDelivr 加速或自行託管字型。

---

## 元件樣式檔案說明

| 檔案 | 作用 |
|------|------|
| `custom.scss` | 全域性變數、TOC 捲軸 |
| `_code.scss` | 程式碼區塊全部樣式 |
| `_footer.scss` | Footer 執行時長按鈕 |
| `_homepage-grid.scss` | 首頁雙欄網格 |
| `_mobile-menu.scss` | 行動版頂部導覽列 |
| `_timeline.scss` | 時間軸 Shortcode 樣式 |
| `_title.scss` | 標題分隔線 Shortcode 樣式 |

每個檔案職責單一，可以獨立修改，不互相影響。

---

## 關閉首頁網格版面

如果偏好傳統的單欄列表，編輯 `params.toml`：

```toml
[homepage]
    grid = false
```

---

## 覆寫佈景主題版面

如果需要修改佈景主題的其他版面檔案，在 `layouts/` 目錄下建立同名檔案即可覆寫：

例如，要修改文章頁版面，在 `hugo-theme-stack-v4/layouts/single.html` 中檢視原檔案，然後複製到 `layouts/single.html` 並修改。

> Hugo 的覆寫機制會優先使用專案根目錄下的同名檔案，佈景主題檔案作為備援。
