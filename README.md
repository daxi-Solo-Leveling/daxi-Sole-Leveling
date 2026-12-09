# 大溪天龍 GitHub Pages Hub

這是一個可部署到 GitHub Pages 的繁體中文響應式網站。

## 內容
- 品牌首頁與教學理念
- 高中數學、英文、自然科課程介紹
- 一對一課程介紹
- 教學特色
- 大溪天龍既有網站入口
- 電話、LINE、地址聯絡資訊
- SEO 基礎：title、description、canonical、Open Graph、JSON-LD、robots.txt、sitemap.xml

## 部署步驟
1. 在 GitHub 建立一個新的公開 Repository，名稱建議：`daxitianlong-hub`
2. 將本資料夾內所有檔案上傳到 Repository 根目錄。
3. 開啟 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
6. 等待 GitHub Pages 完成部署。網址格式通常為：
   `https://你的GitHub帳號.github.io/daxitianlong-hub/`

## 上線前一定要修改
在 `index.html`、`robots.txt`、`sitemap.xml` 將 `YOUR-GITHUB-USERNAME` 改成你的 GitHub 使用者名稱。
`index.html` 的 canonical、Open Graph URL，以及 JSON-LD 的電話、地址與 LINE 資訊，請在發布前再次核對。
若實際 LINE 官方帳號連結不同，請將 LINE 按鈕的網址替換為正確連結。

## Google 收錄
網站成功發布後：
1. 到 Google Search Console 新增網址前綴資源。
2. 輸入實際 GitHub Pages 網址並完成驗證。
3. 提交 `https://你的GitHub帳號.github.io/daxitianlong-hub/sitemap.xml`。
4. 使用網址檢查測試首頁，確認可供 Google 擷取。

注意：提交 Sitemap 不代表保證立即收錄或排名。請持續更新原創、準確的課程資訊。
