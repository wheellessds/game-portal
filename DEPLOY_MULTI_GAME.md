# 🎮 多遊戲平台部署指南 (WheellessD's Game Hub)

這份指南說明如何在伺服器上架設遊戲大廳，並將多個遊戲整合到同一個網址下。

## 第一階段：建立遊戲大廳

1. **上傳 `game-portal` 資料夾** 到伺服器（例如 `/var/www/game-portal`）。
2. **安裝依賴並啟動：**
   ```bash
   cd /var/www/game-portal
   npm install
   pm2 start server.js --name "game-portal"
   ```

## 第二階段：修改 Nginx 實現分流

我們要讓 `/` 指向大廳，`/drone/` 指向無人機遊戲。

1. **編輯 Nginx 設定：**
   ```bash
   sudo nano /etc/nginx/sites-available/neuro-game
   ```
2. **替換為以下內容：**
   ```nginx
   server {
       listen 80;
       server_name wheellessd.qzz.io;

       # 遊戲大廳
       location / {
           proxy_pass http://localhost:4000/;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
       }

       # 無人機遊戲
       location /drone/ {
           proxy_pass http://localhost:3000/;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
       }
   }
   ```
3. **測試並重啟 Nginx：**
   ```bash
   sudo nginx -t
   sudo systemctl restart nginx
   ```

## 第三階段：新遊戲上架模板

每當你想放一個新遊戲：
1. **上傳遊戲代碼** 到新資料夾（如 `/var/www/my-new-game`）。
2. **分配一個新 Port**（如 3001）。
3. **用 PM2 啟動：** `PORT=3001 pm2 start server.js --name "new-game"`。
4. **在 Nginx 加入新路徑：**
   ```nginx
   location /new-game/ {
       proxy_pass http://localhost:3001/;
       ...
   }
   ```
5. **在遊戲大廳的 `index.html` 加入卡片：** 修改 `GAMES` 陣列。

---

## ⚠️ 重要叮嚀：路徑問題

當遊戲從 `/` 換到 `/drone/` 時，如果網頁裡的圖片是用 `<img src="/logo.png">`，會找不到檔案（因為它會去 `domain.com/logo.png` 找，而不是 `domain.com/drone/logo.png`）。

**解決方案：**
- 在前端使用相對路徑： `<img src="./logo.png">`
- 或在 Nginx 做路徑重寫（較複雜）
- 或在 Vite 設定 `base: '/drone/'` 重新 build
