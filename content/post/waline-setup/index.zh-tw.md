---
title: "設定 Waline 留言區"
description: "使用 Waline 為你的部落格新增免費的留言功能，本文引導你參考官方文件完成部署，並在本範本中完成設定。"
date: 2026-04-11
lastmod: 2026-04-23
weight: 3
categories:
    - Tutorial
tags:
    - Hugo
    - Waline
    - 留言
    - Vercel
---

[Waline](https://waline.js.org/) 是一款安全、簡潔的留言系統，支援 Markdown，免費部署，不需要使用者註冊即可留言。

範本預設關閉留言。部署自己的 Waline 服務後，填寫服務位址並啟用留言。

---

## 第一步：部署 Waline 服務端

請參考 **Waline 官方快速上手文件** 完成服務端的部署：

👉 [https://waline.js.org/guide/get-started/](https://waline.js.org/guide/get-started/)

官方文件提供了在 Vercel 上的**免費一鍵部署**方案，整個過程大約 5 分鐘。

部署完成後，你會取得一個 Waline 服務位址，類似：
- `https://your-waline-project.vercel.app/` （預設 Vercel 網域名稱）
- 或者你繫結的自訂網域名稱

記下這個位址，下一步會用到。

---

## 第二步：在本範本中設定

編輯 `config/_default/params.toml`，填入你的服務位址：

```toml
[comments]
    enabled  = true
    provider = "waline"

[comments.waline]
    serverURL = "https://your-waline-project.vercel.app/"  # ← 填入你的位址
    pageview  = true       # 同時開啟文章閱讀量統計

    # 可選：自訂表情包（預設微博表情）
    emoji = ["https://unpkg.com/@waline/emojis@1.0.1/weibo"]

    # 留言必填欄位
    requiredMeta = ["name"]

    [comments.waline.locale]
        admin = "Admin"    # 管理員標示
```

儲存後重新啟動 `hugo server`，文章頁面底部會出現留言區。

---

## 功能說明

### 閱讀量統計
設定 `pageview = true` 後，文章頭部會自動顯示閱讀量（需要 Waline 服務端支援）。

### 留言管理後臺
造訪 `https://your-waline-project.vercel.app/ui/` 進入管理介面，第一個註冊的帳號自動成為管理員，可以稽核、刪除留言。

### 郵件通知
有人回覆時可以透過郵件通知部落客，需要在 Vercel 環境變數中設定 SMTP 資訊，詳見 [官方文件 - 留言通知](https://waline.js.org/guide/features/notification.html)。

---

## 常見問題

**留言區不顯示？**  
檢查 `serverURL` 結尾是否有斜槓 `/`，以及 Vercel 服務是否正常執行（直接造訪 serverURL 應該能看到 Waline 歡迎頁）。

**Cookie 提示遮住留言區？**  
如果開啟了 Cookie 同意功能，使用者需先接受「功能性 Cookie」後留言區才會顯示。可以在 `params.toml` 中關閉 Cookie 提示，或引導使用者接受。
