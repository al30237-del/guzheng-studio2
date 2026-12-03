# 弦上山水｜古箏教室

繁體中文 21 弦互動古箏入門網站。Three.js 0.160.0（CDN）與原生 Web Audio API 合成音訊，不需後端。

## GitHub Pages
1. 建立公開 repository，將 ZIP 解壓後的所有檔案上傳至 repository 根目錄。
2. Settings → Pages → Deploy from a branch → main / (root) → Save。
3. 開啟 Pages 顯示的 HTTPS 網址。首次載入需網路以取得 Three.js。

## 本機
在目錄執行 `python -m http.server 8000`，開啟 http://localhost:8000。不要直接以 file:// 開啟（模組、PWA、麥克風可能受限）。

## 操作
點擊琴弦或弦號按鈕；拖曳旋轉、滾輪縮放、手機單指旋轉雙指縮放。選擇調式、音色及和弦。調音器先選目標弦，再授權麥克風；音高估算限制在目標附近，不能作專業校音保證。使用耳機避免參考音干擾。練習可自動示範、調速、使用節拍器。自訂每行弦號,拍數，例如 21,1。1 弦最高音；D 調最低 D3，最高 D7。

## PWA
HTTPS 下可由支援的瀏覽器安裝。Service Worker 快取本站及成功取得的 CDN 模組；首次離線無法取得未快取模組。更新時修改 sw.js 的 CACHE 版本。

## 檔案
index.html 首頁；style.css 響應式樣式；main.js 3D、調音器與教學邏輯；audio.js 合成器；manifest.webmanifest 安裝資訊；sw.js 快取；icon-192.png、icon-512.png 圖示。

## 限制
未收到指定 PDF，內建三組原創練習，非樂譜轉錄。可於 main.js 的 songs 物件加入經確認的樂譜弦號及拍數。音色為加法合成而非實錄古箏；和弦可能含開放弦以外音高。模型為教學示意，未模擬按滑音與真實指法。麥克風資料只在本機處理。已執行 JavaScript 語法檢查，未完成實機瀏覽器、手機、麥克風與 PWA 安裝測試。
