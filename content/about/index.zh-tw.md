---
title: "關於"
description: "關於本站和作者"
layout: "about"

section_titles:
    links: "🍜 專案 & 連結"
    about_me: "👨 關於我"
    about_site: "🏠 關於網站"
    timeline: "⏳ 架站歷程"

profile:
    name: "生力麵"
    role: "部落客"
    bio: "住在台北，寫寫東西、記記生活。"
    tags: ["部落格", "台北", "生活"]

links:
  - title: GitHub
    description: 我的 GitHub 主頁。
    website: https://github.com/sanmiguelnoodle
    image: brand-github
  - title: 我的信箱
    description: 我的自架信箱，寫信給我請用這個。
    website: https://mail.shungleemain.com
    image: mail
  - title: Hugo
    description: 世界上最快的靜態網站建置框架。
    website: https://gohugo.io
    image: brand-hugo

about_me:
  - label: "所在地"
    text: "台北"
    icon: "map-pin"
  - label: "信箱"
    text: "prumlin@shungleemain.com"
    link: "mailto:prumlin@shungleemain.com"
    icon: "mail"

about_site:
  - label: "框架"
    text: "Hugo"
    link: "https://gohugo.io"
    icon: "brand-hugo"
  - label: "佈景主題"
    text: "Hugo Stack"
    link: "https://stack.jimmycai.com/"
    icon: "layout"
  - label: "部署"
    text: "Cloudflare Pages"
    icon: "cloud-upload"

---

## ⏳ 架站歷程

{{< timeline >}}
    {{< timeline-item date="2026-12" >}}
    用 Hugo 和 Stack 佈景主題架了這個部落格。
    {{< /timeline-item >}}

    {{< timeline-item date="2026-12" >}}
    寫下第一篇文章，部落格正式開始。
    {{< /timeline-item >}}
{{< /timeline >}}
