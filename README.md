# 東華校園時空膠囊 2018：互動詩文地圖（第一版）

## 檔案
- `index.html`：網站主頁（地圖、閱讀欄、導讀）
- `works.json`：去識別化後的 161 篇作品資料

## 部署到 GitHub Pages
1. 新建一個 repository（例如 `ndhu-timecapsule-2018`），上傳 `index.html` 與 `works.json`。
2. Settings → Pages → Source 選 `main` branch、`/ (root)`，儲存。
3. 約一分鐘後即可由 `https://<帳號>.github.io/ndhu-timecapsule-2018/` 瀏覽。

本機預覽：在資料夾內執行 `python3 -m http.server`，再開 `http://localhost:8000`。
（直接雙擊 index.html 會因瀏覽器限制而讀不到 works.json。）

## 分享單篇作品
網址加上 `#w作品編號`，例如 `#w123` 會直接開啟〈東湖水怪〉。

## 公開前待辦
- 照片目前直接連結 TGOS 原平台。建議逐張檢查可辨識人臉，並將照片下載後放入 `photos/` 資料夾，再把 works.json 的 `ph` 欄位改為相對路徑，避免日後失連。
- 確認原平台採用的創用 CC 條款版本，補進頁尾。

## works.json 欄位
id 原圖徵編號｜t 題名｜ph 照片網址｜cap 照片說明｜txt 空間敘事｜p 時段｜z 推定分區｜a 作者系級（小樣本已合併）｜c 匿名回應陣列｜u／ud 延伸連結與說明｜lon／lat 經緯度｜dt 建立日期
