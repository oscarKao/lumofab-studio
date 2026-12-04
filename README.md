# LumoFab Studio

**Version 1.6.2.4** · Parametric Design · Lighting · 3D Printing

LumoFab Studio 是以瀏覽器進行參數化燈具設計及 STL 匯出的靜態網站，提供繁體中文與英文介面。

## 使用方式

以 Chrome 或 Edge 開啟 `index.html`，或使用 GitHub Pages 網址。無需 npm、建置流程或後端伺服器。

## 桌燈規格

- 預設 Kit LED 001，保留 E27 選項。
- 底座尺寸上限 Ø270 × H200 mm；燈罩尺寸上限 Ø200 × H250 mm。
- 新版底座及燈罩卡扣；電線出口預設 0°。
- 支援 JSON 專案匯入／匯出及 STL 匯出。
- 卡扣實際組裝、列印公差、耐久與燈具熱安全須自行驗證。

## GitHub Pages 發布

1. 建立 repository（建議名稱 `lumofab-studio`）。GitHub Free 的 Pages 通常使用公開 repository。
2. 解壓縮發布包，將 `index.html`、`README.md`、`.nojekyll` 放在 repository 根目錄，提交至 `main`。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → /(root) → Save。
4. 等待部署完成後，從 Settings → Pages 的 Visit site 開啟網站。

## 資料與權利

本發布包保留原始網站 HTML，包含內嵌卡扣模型資料。公開網站的程式與內嵌模型可被訪客取得；確認有權公開後再上傳。本包不附加開源授權，亦不代表已授權第三方重新散布。瀏覽器本機儲存不會自動同步至其他裝置或從離線版搬移至 GitHub Pages；請先匯出 JSON 備份。
