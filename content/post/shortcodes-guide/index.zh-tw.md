---
title: "Shortcodes 使用指南"
description: "本範本內建了時間軸、標題分隔線等自訂 Shortcodes，本文展示所有 Shortcode 的實際渲染效果。"
date: 2026-04-14
lastmod: 2026-04-23
categories:
    - Tutorial
tags:
    - Hugo
    - Shortcodes
---

Hugo Shortcodes 是在 Markdown 中嵌入特殊元件的方式。本文展示所有自訂 Shortcode 的**實際渲染效果**。

---

## 標題分隔線 (title)

適合日記、健身紀錄、學習筆記等需要分段小標題的內容。

**用法：**
```markdown
{{</* title "標題文字" "顏色" */>}}
```

**實際效果——不同顏色展示：**

{{< title "綠色標題" "green" >}}

這是綠色分隔線下的內容，適合運動、健康類紀錄。

{{< title "藍色標題" "blue" >}}

這是藍色分隔線下的內容，適合技術、學習類紀錄。

{{< title "橙色標題" "orange" >}}

這是橙色分隔線下的內容，適合創意、設計類紀錄。

{{< title "紫色標題" "purple" >}}

這是紫色分隔線下的內容，適合日記、隨筆類紀錄。

{{< title "自訂顏色 #E91E63" "#E91E63" >}}

也可以直接使用十六進位制顏色值。

---

## 時間軸 (timeline)

適合展示個人經歷、專案里程碑、技術成長軌跡等。

**用法：**
```markdown
{{</* timeline */>}}
{{</* timeline-item date="2024-01" */>}}
內容...
{{</* /timeline-item */>}}
{{</* /timeline */>}}
```

**實際效果：**

{{< timeline >}}

{{< timeline-item date="2024-01" >}}
開始學習 Hugo，瞭解靜態部落格的優勢與生態。
{{< /timeline-item >}}

{{< timeline-item date="2024-06" >}}
部落格正式上線，發佈第一篇技術文章，收穫了第一批讀者。
{{< /timeline-item >}}

{{< timeline-item date="2025-01" >}}
引入 Waline 留言系統，與讀者建立互動，留言區逐漸活躍。
{{< /timeline-item >}}

{{< timeline-item date="2025-09" >}}
對部落格佈景主題進行美化改造，新增 Mac 風格程式碼區塊、Stats 統計頁等功能。
{{< /timeline-item >}}

{{< /timeline >}}

時間軸內容支援完整 Markdown，如 **粗體**、`行內程式碼`、[連結](#) 等。

---

## 程式碼區塊功能（佈景主題增強）

程式碼區塊本身不是 Shortcode，但本範本對其進行了增強：

### 複製按鈕

每個程式碼區塊右上角都有複製按鈕（在程式碼區塊的 macOS 頂端列內）：

```javascript
// 點選右上角的複製按鈕試試
function greet(name) {
    return `Hello, ${name}!`;
}
console.log(greet("Hugo"));
```

### 自動收合長程式碼

超過 600px 高度的程式碼區塊會自動收合，底部出現「展開程式碼」按鈕。這是一段用於測試收合功能的長程式碼：

```python
# 這段程式碼足夠長，會觸發自動收合
import os
import sys
import json
import time
import datetime

class BlogStats:
    def __init__(self, posts_dir: str):
        self.posts_dir = posts_dir
        self.posts = []
        self.total_words = 0
        self.categories = {}
        self.tags = {}

    def scan_posts(self):
        """掃描所有文章目錄"""
        for root, dirs, files in os.walk(self.posts_dir):
            for file in files:
                if file.endswith('.md'):
                    filepath = os.path.join(root, file)
                    self.parse_post(filepath)

    def parse_post(self, filepath: str):
        """解析單篇文章的 front matter"""
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()

        # 提取 front matter
        if content.startswith('---'):
            end = content.find('---', 3)
            if end > 0:
                front_matter = content[3:end].strip()
                body = content[end+3:].strip()
                self.total_words += len(body.split())
                self.parse_front_matter(front_matter)

    def parse_front_matter(self, front_matter: str):
        """解析 YAML front matter"""
        for line in front_matter.split('\n'):
            if line.startswith('categories:'):
                pass  # 簡化處理
            elif line.startswith('tags:'):
                pass  # 簡化處理
            elif line.startswith('    - '):
                tag = line.strip().lstrip('- ')
                self.tags[tag] = self.tags.get(tag, 0) + 1

    def get_report(self) -> dict:
        """生成統計報告"""
        return {
            'total_posts': len(self.posts),
            'total_words': self.total_words,
            'categories': sorted(
                self.categories.items(),
                key=lambda x: x[1],
                reverse=True
            ),
            'tags': sorted(
                self.tags.items(),
                key=lambda x: x[1],
                reverse=True
            )[:20],
        }

if __name__ == '__main__':
    stats = BlogStats('./content/post')
    stats.scan_posts()
    report = stats.get_report()
    print(json.dumps(report, ensure_ascii=False, indent=2))
```


## 如何建立自己的 Shortcode

在 `layouts/shortcodes/` 下新建 HTML 檔案即可。例如建立 `badge.html`：

```html
<!-- layouts/shortcodes/badge.html -->
<span style="
  display: inline-block;
  padding: 2px 10px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
  background: {{ .Get 1 | default `var(--accent-color)` }};
  color: {{ .Get 2 | default `#fff` }};
">{{ .Get 0 }}</span>
```

使用：`{{</* badge "New" "#059669" */>}}`
