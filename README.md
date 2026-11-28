## 简体中文

用于 **Shadowrocket**、**Surge**、**Loon**、**Quantumult X** 和 **Proxypin** 的 `response-body` 脚本，支持在响应体中嗅探（Sniff）真实 SKU 并按规则替换为目标 SKU。

### 仓库与脚本链接

* **Git Clone (HTTPS)**：`https://github.com/azmedia2006/gemini-sku-rewriter.git`

* **Git Clone (SSH)**：`git@github.com:azmedia2006/gemini-sku-rewriter.git`

* **Raw 脚本直链 (`main`)**：

  ```
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  
  ```

### 功能说明

* **SKU 嗅探 (`SNIFF`)**：按域名白名单 `HOSTS` 与正则匹配捕获响应中的产品 ID，通过 `$persistentStore` 去重（最多缓存 300 条），发现新 SKU 时推送 `$notify` 通知并打印日志。

* **双模式替换 (`REWRITE`)**：优先解析 JSON 并递归替换所有 `key` 和 `value`，避免破坏结构；非 JSON 响应自动回退为纯文本替换。

### 配置项 (`CONFIG`)

| 字段 | 类型 | 默认值 | 说明 | 
| ----- | ----- | ----- | ----- | 
| `REWRITE` | `boolean` | `true` | 是否启用 `MAP` 规则替换 | 
| `SNIFF` | `boolean` | `false` | 是否开启嗅探模式（开启时仅记录，不修改响应） | 
| `NOTIFY` | `boolean` | `true` | 捕获到新 SKU 时是否弹窗通知 | 
| `SNIFF_ALL_HOSTS` | `boolean` | `false` | 为 `true` 时忽略 `HOSTS` 白名单，扫描全部域名 | 
| `HOSTS` | `string[]` | `[...]` | 允许执行嗅探的域名关键词列表 | 

### 使用步骤

1. **抓包获取真实 SKU** 将脚本中的配置改为 `SNIFF: true, REWRITE: false`，在代理工具中开启对应域名的 **MITM**，进入商品/订阅页面触发请求，从通知或控制台日志（`[gemini_sku][sniff] SKU MOI: ...`）复制真实 SKU。

2. **填入映射并启用替换** 将捕获到的原始 SKU 填入 `MAP` 数组，改回 `SNIFF: false, REWRITE: true` 后重载脚本即可：

```
var MAP = [
  ["g1.ios.ai.2tb.m.1month_ip_90p.acq", "g1.ios.2tb.ai.m.1month_eft"],
  ["g1.ios.ai.2tb.m.1month_ip_90p", "g1.ios.2tb.ai.m.1month_eft"]
];

```

> 源 SKU 必须与抓包结果完全一致，否则不会匹配替换。

### 规则配置示例

**Surge / Shadowrocket / Loon**

```
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com

```

**Quantumult X**

```
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com

```

## English

A lightweight `response-body` script for **Shadowrocket**, **Surge**, **Loon**, **Quantumult X**, and **Proxypin** to sniff product SKUs from response payloads and rewrite them based on a custom `MAP`.

### Repository & Raw Links

* **Git Clone (HTTPS)**: `https://github.com/azmedia2006/gemini-sku-rewriter.git`

* **Git Clone (SSH)**: `git@github.com:azmedia2006/gemini-sku-rewriter.git`

* **Raw Script URL (`main`)**:

  ```
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  
  ```

### Features

* **SKU Sniffing (`SNIFF`)**: Matches SKU patterns against allowed `HOSTS`, deduplicates entries via `$persistentStore` (up to 300 items), and alerts via `$notify` and console logs.

* **JSON-Safe Rewriting (`REWRITE`)**: Recursively traverses JSON keys and values before falling back to raw string replacement for non-JSON responses.

### Configuration (`CONFIG`)

| Key | Type | Default | Description | 
| ----- | ----- | ----- | ----- | 
| `REWRITE` | `boolean` | `true` | Enable or disable SKU replacement via `MAP` | 
| `SNIFF` | `boolean` | `false` | Enable read-only sniffing mode | 
| `NOTIFY` | `boolean` | `true` | Show system notification when a new SKU is found | 
| `SNIFF_ALL_HOSTS` | `boolean` | `false` | Scan all domains regardless of `HOSTS` | 
| `HOSTS` | `string[]` | `[...]` | Target domain substrings for `SNIFF` | 

### Usage

1. Set `SNIFF: true` and `REWRITE: false`, enable **MITM** for target hosts, open the purchase page, and copy the captured SKU from notifications or logs.

2. Paste the exact SKU into `MAP`, switch back to `SNIFF: false` and `REWRITE: true`, and reload your proxy configuration.

### Proxy Configuration

**Surge / Shadowrocket / Loon**

```
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com

```

**Quantumult X**

```
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com

```

## Tiếng Việt

Script `response-body` dùng cho **Shadowrocket**, **Surge**, **Loon**, **Quantumult X** và **Proxypin** để dò (sniff) mã SKU thật từ phản hồi mạng và thay thế theo danh sách `MAP`.

### Link Git & Link Raw

* **Git Clone (HTTPS)**: `https://github.com/azmedia2006/gemini-sku-rewriter.git`

* **Git Clone (SSH)**: `git@github.com:azmedia2006/gemini-sku-rewriter.git`

* **Link Raw Script (`main`)**:

  ```
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  
  ```

### Tính năng

* **Dò SKU (`SNIFF`)**: Lọc theo danh sách tên miền `HOSTS`, tự chống trùng qua `$persistentStore` (tối đa 300 mục) và báo qua `$notify` + console log.

* **Thay thế an toàn (`REWRITE`)**: Ưu tiên duyệt đệ quy JSON (`key` & `value`) để tránh hỏng cấu trúc dữ liệu, tự động chuyển sang thay chuỗi thô nếu body không phải JSON.

### Cách dùng nhanh

1. Đặt `SNIFF: true, REWRITE: false`, bật **MITM** cho các domain Google/Apple, mở trang mua gói để lấy chuỗi SKU thật từ thông báo hoặc log.

2. Dán chuỗi SKU thật vào `MAP`, đặt lại `SNIFF: false, REWRITE: true` rồi reload script trên app proxy.

### Cấu hình mẫu trên app Proxy

**Surge / Shadowrocket / Loon**

```
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com

```

**Quantumult X**

```
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com

```

### Files

* `gemini_sku.js` — Script chính (Sniff & Rewrite)

* `logo.svg` — Banner repository

* `README.md` — Tài liệu hướng dẫn

Copyright © 2026 azmedia2006. Only for personal testing and network debugging.
