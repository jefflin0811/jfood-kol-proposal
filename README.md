# 姊夫嚴選 × KOL 合作提案（網頁版）

由「姊夫嚴選_KOL合作提案-2026.pptx」轉製的靜態單頁網站，純 HTML / CSS / JS，無需建置流程，可直接部署於 Vercel、GitHub Pages 或任何靜態主機。

## 本機預覽

```bash
cd site
python3 -m http.server 8080
# 開啟 http://localhost:8080
```

## 部署到 Vercel

不需要任何設定檔——Vercel 偵測到純靜態專案會直接原樣部署 `index.html`。

## 檔案結構

```
index.html
assets/
  css/styles.css
  js/script.js
  images/   (從原簡報匯出並優化的圖片)
```
