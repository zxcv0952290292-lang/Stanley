# ETF 回測互動圖表（GitHub Pages 版｜上傳 CSV）

這是一個「純靜態」的互動頁面：拖曳上傳 CSV → 勾選 ETF → 看曲線 / 做定期定額試算。

## 你可以用兩種方式發佈到 GitHub Pages（擇一即可）

### A) 用 /docs 發佈（推薦、最不容易踩雷）
1. 把整包檔案上傳到 GitHub（Public repo）
2. GitHub Repo → Settings → Pages
3. Build and deployment：
   - Source：Deploy from a branch
   - Branch：main
   - Folder：/docs
4. 等 GitHub 顯示你的公開網址（格式通常是 https://<帳號>.github.io/<repo>/ ）

> 這包已經把網站檔案放在 `docs/` 裡了，最省事。

### B) 用 root（如果你想把檔案放在根目錄）
1. Repo → Settings → Pages
2. Folder 改成 /(root)
3. 確保根目錄下有 `index.html`（這包也有）

## CSV 格式
- 寬表（推薦）：
  Date,SPY,QQQ,0050
  2005-01-03,120.07,39.56,44.13

- 長表：
  Date,Ticker,Price
  2005-01-03,SPY,120.07

欄位名稱大小寫不拘；Date / Ticker / Price 也支援中文（日期/代碼/收盤）。

## 快速測試
- 你可以先按頁面上的「載入範例資料」或下載 `sample_prices.csv` 自己改。
