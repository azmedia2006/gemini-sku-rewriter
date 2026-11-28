<p align="center">
  <img src="./logo-js.svg" alt="gemini-sku-rewriter" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/azmedia2006/gemini-sku-rewriter/stargazers"><img src="https://img.shields.io/github/stars/azmedia2006/gemini-sku-rewriter?style=flat-square&color=f7df1e&labelColor=0d1117" alt="GitHub Stars"></a>
  <a href="https://github.com/azmedia2006/gemini-sku-rewriter/network/members"><img src="https://img.shields.io/github/forks/azmedia2006/gemini-sku-rewriter?style=flat-square&color=58a6ff&labelColor=0d1117" alt="GitHub Forks"></a>
  <a href="https://github.com/azmedia2006/gemini-sku-rewriter/issues"><img src="https://img.shields.io/github/issues/azmedia2006/gemini-sku-rewriter?style=flat-square&color=3fb950&labelColor=0d1117" alt="GitHub Issues"></a>
  <a href="https://github.com/azmedia2006/gemini-sku-rewriter/blob/main/LICENSE"><img src="https://img.shields.io/github/license/azmedia2006/gemini-sku-rewriter?style=flat-square&color=8b949e&labelColor=0d1117" alt="License"></a>
  <a href="https://shopkey.azmedia247.com/"><img src="https://img.shields.io/badge/ShopKey-azmedia247.com-f7df1e?style=flat-square&labelColor=0d1117" alt="ShopKey AZMedia247"></a>
</p>

<p align="center">
  <a href="#简体中文">简体中文</a> ·
  <a href="#english">English</a> ·
  <a href="#tiếng-việt">Tiếng Việt</a> ·
  <a href="https://shopkey.azmedia247.com/">ShopKey Store</a>
</p>

---

## 简体中文

用于 **Shadowrocket**、**Surge**、**Loon**、**Quantumult X** 和 **Proxypin** 的 `response-body` 脚本，支持在响应体中嗅探（Sniff）真实 SKU 并按规则替换为目标 SKU。

### 仓库与脚本链接

* **仓库主页**：`https://github.com/azmedia2006/gemini-sku-rewriter`
* **官方商店 / 账号与密钥服务**：[https://shopkey.azmedia247.com/](https://shopkey.azmedia247.com/)
* **Git Clone (HTTPS)**：`https://github.com/azmedia2006/gemini-sku-rewriter.git`
* **Git Clone (SSH)**：`git@github.com:azmedia2006/gemini-sku-rewriter.git`
* **Raw 脚本直链 (`main`)**：
  ```text
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  ```

### 功能说明

* **SKU 嗅探 (`SNIFF`)**：按域名白名单 `HOSTS` 与正则匹配捕获响应中的产品 ID，通过 `$persistentStore` 去重（最多缓存 300 条），发现新 SKU 时推送 `$notify` 通知并打印日志。
* **双模式替换 (`REWRITE`)**：优先解析 JSON 并递归替换所有 `key` 和 `value`，避免破坏结构；非 JSON 响应自动回退为纯文本替换。

### 配置项 (`CONFIG`)

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `REWRITE` | `boolean` | `true` | 是否启用 `MAP` 规则替换 |
| `SNIFF` | `boolean` | `false` | 是否开启嗅探模式（开启时仅记录，不修改响应） |
| `NOTIFY` | `boolean` | `true` | 捕获到新 SKU 时是否弹窗通知 |
| `SNIFF_ALL_HOSTS` | `boolean` | `false` | 为 `true` 时忽略 `HOSTS` 白名单，扫描全部域名 |
| `HOSTS` | `string[]` | `[...]` | 允许执行嗅探的域名关键词列表 |

### 使用步骤

1. **抓包获取真实 SKU**
   将脚本中的配置改为 `SNIFF: true, REWRITE: false`，在代理工具中开启对应域名的 **MITM**，进入商品/订阅页面触发请求，从通知或控制台日志（`[gemini_sku][sniff] SKU MOI: ...`）复制真实 SKU。
2. **填入映射并启用替换**
   将捕获到的原始 SKU 填入 `MAP` 数组，改回 `SNIFF: false, REWRITE: true` 后重载脚本即可：
   ```javascript
   var MAP = [
     ["g1.ios.ai.2tb.m.1month_ip_90p.acq", "g1.ios.2tb.ai.m.1month_eft"],
     ["g1.ios.ai.2tb.m.1month_ip_90p", "g1.ios.2tb.ai.m.1month_eft"]
   ];
   ```
   > 源 SKU 必须与抓包结果完全一致，否则不会匹配替换。

### 规则配置示例

**Surge / Shadowrocket / Loon**
```ini
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com
```

**Quantumult X**
```ini
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com
```

### 支持与更多服务

* 如果这个项目对你有帮助，欢迎在右上角点一个 **Star ⭐** 支持一下。
* 需要正版软件密钥、AI 会员及各类数字订阅服务，欢迎访问我们的官方商店：**[ShopKey AZMedia247](https://shopkey.azmedia247.com/)**。

---

## English

A lightweight `response-body` script for **Shadowrocket**, **Surge**, **Loon**, **Quantumult X**, and **Proxypin** to sniff product SKUs from response payloads and rewrite them based on a custom `MAP`.

### Repository & Store Links

* **Repository**: `https://github.com/azmedia2006/gemini-sku-rewriter`
* **Official Digital Store**: [https://shopkey.azmedia247.com/](https://shopkey.azmedia247.com/)
* **Git Clone (HTTPS)**: `https://github.com/azmedia2006/gemini-sku-rewriter.git`
* **Git Clone (SSH)**: `git@github.com:azmedia2006/gemini-sku-rewriter.git`
* **Raw Script URL (`main`)**:
  ```text
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  ```

### Features

* **SKU Sniffing (`SNIFF`)**: Matches SKU patterns against allowed `HOSTS`, deduplicates entries via `$persistentStore` (up to 300 items), and alerts via `$notify` and console logs.
* **JSON-Safe Rewriting (`REWRITE`)**: Recursively traverses JSON keys and values before falling back to raw string replacement for non-JSON responses.

### Configuration (`CONFIG`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `REWRITE` | `boolean` | `true` | Enable or disable SKU replacement via `MAP` |
| `SNIFF` | `boolean` | `false` | Enable read-only sniffing mode |
| `NOTIFY` | `boolean` | `true` | Show system notification when a new SKU is found |
| `SNIFF_ALL_HOSTS` | `boolean` | `false` | Scan all domains regardless of `HOSTS` |
| `HOSTS` | `string[]` | `[...]` | Target domain substrings for `SNIFF` |

### Usage

1. Set `SNIFF: true` and `REWRITE: false`, enable **MITM** for target hosts, open the purchase page, and copy the captured SKU from notifications or logs.
2. Paste the exact SKU into `MAP`, switch back to `SNIFF: false` and `REWRITE: true`, and reload your proxy configuration:
   ```javascript
   var MAP = [
     ["g1.ios.ai.2tb.m.1month_ip_90p.acq", "g1.ios.2tb.ai.m.1month_eft"],
     ["g1.ios.ai.2tb.m.1month_ip_90p", "g1.ios.2tb.ai.m.1month_eft"]
   ];
   ```

### Proxy Configuration

**Surge / Shadowrocket / Loon**
```ini
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com
```

**Quantumult X**
```ini
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com
```

### Support & Store

* If you find this script useful, please give the repository a **Star ⭐** to support ongoing updates.
* Looking for software keys, AI plans, and digital subscriptions? Visit our store at **[ShopKey AZMedia247](https://shopkey.azmedia247.com/)**.

---

## Tiếng Việt

Script `response-body` dùng cho **Shadowrocket**, **Surge**, **Loon**, **Quantumult X** và **Proxypin** để dò (sniff) mã SKU thật từ phản hồi mạng và thay thế theo danh sách `MAP`.

### Link Git, Raw & Website Bán Hàng

* **Trang chủ Repo**: `https://github.com/azmedia2006/gemini-sku-rewriter`
* **Hệ thống bán Key & Tài khoản chính thức**: [https://shopkey.azmedia247.com/](https://shopkey.azmedia247.com/)
* **Git Clone (HTTPS)**: `https://github.com/azmedia2006/gemini-sku-rewriter.git`
* **Git Clone (SSH)**: `git@github.com:azmedia2006/gemini-sku-rewriter.git`
* **Link Raw Script (`main`)**:
  ```text
  https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js
  ```

### Tính năng

* **Dò SKU (`SNIFF`)**: Lọc theo danh sách tên miền `HOSTS`, tự chống trùng qua `$persistentStore` (tối đa 300 mục) và báo qua `$notify` + console log.
* **Thay thế an toàn (`REWRITE`)**: Ưu tiên duyệt đệ quy JSON (`key` & `value`) để tránh hỏng cấu trúc dữ liệu, tự động chuyển sang thay chuỗi thô nếu body không phải JSON.

### Cấu hình (`CONFIG`)

| Tham số | Kiểu | Mặc định | Mô tả |
| :--- | :--- | :--- | :--- |
| `REWRITE` | `boolean` | `true` | Bật/tắt chế độ thay thế SKU theo `MAP` |
| `SNIFF` | `boolean` | `false` | Bật chế độ chỉ dò SKU (không chỉnh sửa response) |
| `NOTIFY` | `boolean` | `true` | Hiển thị thông báo khi phát hiện SKU mới |
| `SNIFF_ALL_HOSTS` | `boolean` | `false` | Bỏ qua bộ lọc `HOSTS` và quét toàn bộ tên miền |
| `HOSTS` | `string[]` | `[...]` | Danh sách từ khóa tên miền được phép quét khi `SNIFF` |

### Cách dùng nhanh

1. Đặt `SNIFF: true, REWRITE: false`, bật **MITM** cho các domain Google/Apple, mở trang mua gói để lấy chuỗi SKU thật từ thông báo hoặc log.
2. Dán chuỗi SKU thật vào `MAP`, đặt lại `SNIFF: false, REWRITE: true` rồi reload script trên app proxy:
   ```javascript
   var MAP = [
     ["g1.ios.ai.2tb.m.1month_ip_90p.acq", "g1.ios.2tb.ai.m.1month_eft"],
     ["g1.ios.ai.2tb.m.1month_ip_90p", "g1.ios.2tb.ai.m.1month_eft"]
   ];
   ```
   > Chuỗi gốc trong `MAP` phải khớp chính xác với chuỗi bắt được từ response.

### Cấu hình mẫu trên app Proxy

**Surge / Shadowrocket / Loon**
```ini
[Script]
gemini_sku = type=http-response,pattern=^https?:\/\/.*\.google(apis)?\.com\/,requires-body=1,max-size=0,script-path=https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[MITM]
hostname = %APPEND% *.google.com, *.googleapis.com
```

**Quantumult X**
```ini
[rewrite_local]
^https?:\/\/.*\.google(apis)?\.com\/ url script-response-body https://raw.githubusercontent.com/azmedia2006/gemini-sku-rewriter/main/gemini_sku.js

[mitm]
hostname = *.google.com, *.googleapis.com
```

### Cấu trúc thư mục

```text
gemini-sku-rewriter/
├── gemini_sku.js    # Script chính (Sniff & Rewrite)
├── logo-js.svg      # Banner repository phong cách JS
├── icon-js.svg      # Icon vuông (Social Preview / Avatar)
├── LICENSE          # Giấy phép MIT
└── README.md        # Tài liệu hướng dẫn đa ngôn ngữ
```

### Ủng hộ dự án & Dịch vụ của chúng tôi

* Nếu thấy hữu ích, hãy bấm **Star ⭐** ở góc trên bên phải repository để ủng hộ tác giả nhé!
* Mua key bản quyền, nâng cấp AI (Gemini, ChatGPT, Claude...) & tài khoản số uy tín tại: **[https://shopkey.azmedia247.com/](https://shopkey.azmedia247.com/)**

---

<p align="center">
  Copyright © 2026 <strong>azmedia2006</strong> · <a href="https://shopkey.azmedia247.com/">shopkey.azmedia247.com</a> · Released under the MIT License
</p>
