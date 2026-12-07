# 劉怡汝｜全生涯財富管理與資產傳承規劃系統

會談用的單頁財富規劃工具。整個網站就是這個資料夾，用瀏覽器開啟即可，沒有建置步驟，也沒有後端。

## 隱私

- 試算全部在瀏覽器裡完成。
- 客戶資料自動存在這台裝置的 localStorage，不會送到任何伺服器。
- 沒有分析、沒有追蹤、沒有帳號。
- 換手機、平板或筆電時，用頁首的「匯出／匯入」下載 JSON，到另一台打開同一個網址再匯入。

## 本機開啟

在這個資料夾執行：

```bash
python3 -m http.server 8080
```

然後打開 <http://localhost:8080>。第一次使用可按「載入示範案例」看一戶虛構家庭。

## 圖表

Chart.js 4.4.1（MIT）放在 `vendor/chart.umd.min.js`，頁面不連外部 CDN。授權全文見 `vendor/chartjs-LICENSE.md`。

## 放到網路上

任何靜態網站空間都可以。不需要 build 指令，發布目錄就是有 `index.html` 的這一層。

Cloudflare Pages、Netlify 或 Vercel 都可以：把這個儲存庫接上去，框架選「無／其他」，建置指令留空，輸出目錄用專案根目錄。

連結預覽（LINE、訊息）若沒有顯示圖片，把 `index.html` 裡的 `og:image`、`twitter:image` 改成完整網址，並加上：

```html
<meta property="og:url" content="https://你的網域/">
<meta property="og:image" content="https://你的網域/og-image.png">
```
