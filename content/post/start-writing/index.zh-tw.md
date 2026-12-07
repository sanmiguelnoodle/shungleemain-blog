---
title: "開始寫部落格：Markdown 入門與多語言寫作"
description: "學習如何建立第一篇部落格文章，掌握 Markdown 基本語法，以及如何編寫中英雙語文章。"
date: 2026-04-12
lastmod: 2026-04-23
weight: 4
categories:
    - Tutorial
tags:
    - Hugo
    - Markdown
    - 寫作
    - 多語言
---

## 建立第一篇文章

### 方式一：使用命令建立（推薦）

```bash
# 建立繁體中文文章
hugo new content post/my-first-post/index.zh-tw.md

# 同時建立對應的英文版
hugo new content post/my-first-post/index.en.md
```

Hugo 會根據 `archetypes/default.md` 範本自動填充初始內容。

編輯新文章後，用 `hugo server -D` 預覽草稿。準備發佈時改成 `draft: false`，確認日期不晚於今天，提交併推送到部署分支。

### 方式二：手動建立

在 `content/post/` 下新建一個資料夾，然後在其中建立 `index.zh-tw.md`：

```
content/
└── post/
    └── my-first-post/       ← 文章目錄（名稱即 URL）
        ├── index.zh-tw.md      ← 繁體中文內文
        ├── index.en.md      ← 英文內文（可選）
        └── cover.jpg        ← 封面圖（可選）
```

---

## Front Matter 說明

每篇文章頂部的 `---` 之間的部分叫 Front Matter，用於定義文章後設資料：

```yaml
---
title: "文章標題"
description: "文章摘要，顯示在列表頁和 SEO 描述中"
date: 2026-04-12          # 發佈日期
lastmod: 2026-04-23       # 最後修改日期（可選）
draft: false              # true = 草稿，不會發布
categories:
    - Technology          # 分類（建議只選一個）
tags:
    - Hugo                # 標籤（可多個）
    - Markdown
image: cover.jpg          # 封面圖（相對於文章目錄）
---
```

> **提示**：`date` 決定文章在列表中的排序順序，未來日期的文章在本地預覽時需要 `hugo server -F` 才能顯示。

---

## Markdown 基本語法

### 標題

```markdown
## 二級標題
### 三級標題
#### 四級標題
```

> 文章內文中不使用一級標題（`# H1`），因為文章的 `title` 欄位已經是 H1。

### 文字樣式

```markdown
**粗體**          加粗
*斜體*            斜體
~~刪除線~~        刪除線
`行內程式碼`        程式碼
```

效果：**粗體**、*斜體*、~~刪除線~~、`行內程式碼`

### 連結和圖片

```markdown
[連結文字](https://example.com)
[內部連結](/post/hello-world/)

![圖片描述](image.jpg)          # 相對路徑（同目錄下）
![圖片描述](/img/photo.jpg)     # 絕對路徑（static 目錄下）
```

### 列表

```markdown
- 無序列表項
- 第二項
  - 巢狀項

1. 有序列表
2. 第二項
3. 第三項
```

### 程式碼區塊

````markdown
```python
def hello():
    print("Hello, World!")
```
````

支援語法突顯：`python`、`go`、`javascript`、`bash`、`toml`、`yaml`、`markdown` 等。

### 引用塊

```markdown
> 這是一段引用內容
> 可以多行
```

效果：

> 這是一段引用內容

### 表格

```markdown
| 列1   | 列2   | 列3   |
|-------|-------|-------|
| 內容1 | 內容2 | 內容3 |
| 內容4 | 內容5 | 內容6 |
```

### 分隔線

```markdown
---
```

---

## 多語言寫作

範本預設發佈繁體中文。要發佈英文，在 `config/_default/languages.toml` 的 `[en]` 下設定 `disabled = false`，然後重新啟動預覽或重新部署。

### 檔案命名規則

| 檔名 | 對應語言 |
|--------|---------|
| `index.zh-tw.md` | 繁體中文 |
| `index.en.md` | 英文 |

兩個檔案放在同一目錄下，Hugo 會自動關聯為同一篇文章的不同語言版本。

### 只寫繁體中文版

如果你不想寫英文版，只建立 `index.zh-tw.md` 即可。

### 新增英文版

1. 在同一目錄下建立 `index.en.md`
2. 翻譯文章內容（Front Matter 的 `title`、`description` 也要翻譯）
3. 圖片等資源兩個語言版本共用，不需要複製

**範例**：

`index.zh-tw.md`：
```yaml
---
title: "我的第一篇文章"
description: "這是我的第一篇部落格文章"
date: 2026-04-12
---
內容...
```

`index.en.md`：
```yaml
---
title: "My First Post"
description: "This is my first blog post"
date: 2026-04-12
---
Content...
```

---

## 插入圖片

### 使用文章目錄下的圖片（推薦）

將圖片放在文章目錄下，然後用相對路徑引用：

```
content/post/my-post/
├── index.zh-tw.md
├── cover.jpg       ← 封面圖
└── screenshot.png  ← 文章內圖片
```

在 Markdown 中：
```markdown
![截圖說明](screenshot.png)
```

封面圖在 Front Matter 中指定：
```yaml
image: cover.jpg
```

### 使用 static 目錄下的圖片

將圖片放在 `static/img/` 下，用絕對路徑引用：
```markdown
![圖片](img/photo.jpg)
```

---

## 使用本範本的 Shortcodes

### 標題分隔線

適合日記類文章的段落分隔：

```markdown
{{</* title "早晨跑步" "green" */>}}

今天跑了 5 公里，狀態不錯。

{{</* title "下午閱讀" "blue" */>}}

讀了兩章《深度工作》。
```

### 時間軸

適合展示經歷、成長軌跡：

```markdown
{{</* timeline */>}}
{{</* timeline-item date="2024-01" */>}}
開始學習程式設計
{{</* /timeline-item */>}}
{{</* timeline-item date="2024-06" */>}}
完成第一個專案
{{</* /timeline-item */>}}
{{</* /timeline */>}}
```

---

## 寫作建議

1. **文章目錄名**即是 URL，建議用英文小寫加連字元，如 `my-first-post`
2. **封面圖**建議尺寸 1200×630px，這也是社交分享時的最佳尺寸
3. **description** 不超過 160 個字元，對 SEO 友好
4. 本地預覽時使用 `hugo server -D` 可以看到草稿文章

祝寫作順暢！✍️
