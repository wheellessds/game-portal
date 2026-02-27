# 🎮 WheellessD's Game Hub (遊戲大廳)

這是一個多遊戲平台的入口網站，旨在將多個獨立運作的 Web 遊戲整合在同一個域名下。

## ✨ 特色
- **高質感介面**：現代深色模式設計，具有動態粒子背景效果。
- **自動化佈局**：透過資料驅動（GAMES 陣列），新增遊戲卡片非常直覺。
- **輕量級**：使用純 HTML/CSS/JS 與 Express 靜態伺服器，性能極佳。
- **多分流支援**：完美配合 Nginx 反向代理進行路徑（Subpath）分流。

## 🚀 快速開始

### 1. 本地開發
```bash
npm install
npm start
```
打開 `http://localhost:4000` 即可預覽。

### 2. 新增遊戲
編輯 `public/index.html` 中的 `GAMES` 陣列：
```javascript
const GAMES = [
    {
        id: 'new-game',
        title: '我的新遊戲',
        description: '遊戲描述...',
        url: '/new-game/',
        tags: ['分類'],
        color: '#ff0000',
        emoji: '🔥',
        status: 'online'
    }
];
```

## 🛠️ 部署說明 (Debian/Ubuntu)
詳細的 Nginx 分流設定與 PM2 部署流程，請參考 [DEPLOY_MULTI_GAME.md](./DEPLOY_MULTI_GAME.md)。

## 📁 檔案結構
- `public/`：存放前端靜態檔案 (HTML, CSS, JS)。
- `server.js`：Express 伺服器入口。
- `nginx-multi-game.conf`：Nginx 設定範本。
- `DEPLOY_MULTI_GAME.md`：伺服器部署指南。
