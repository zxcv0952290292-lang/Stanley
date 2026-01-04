# ETF 回測互動圖表（上傳 CSV 版）

## 部署到 Netlify（最省事）
1. 把整個資料夾拖進 Netlify（或直接拖 ZIP）。
2. Build command 留空、Publish directory 選根目錄（含 index.html 的那層）。
3. Deploy 後就能拿網址嵌 Notion / IG Bio / Threads。

## CSV 格式
- 寬表（推薦）：
  Date,SPY,QQQ,0050
  2005-01-03,120.07,39.56,44.13
- 長表：
  Date,Ticker,Price
  2005-01-03,SPY,120.07

欄位名稱大小寫不拘；Date / Ticker / Price 也支援中文（日期/代碼/收盤）。
