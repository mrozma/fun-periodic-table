# 好玩的週期表

給國中生學理化的平板 web app：互動週期表＋元素圖文＋四種小遊戲＋單元測驗（108 課綱國一～國三化學相關，14 個單元）。

## 啟動

```powershell
npm install      # 第一次才需要
npm run dev      # 開發模式，網址 http://localhost:5173
```

### 用平板開啟
1. 平板和電腦連同一個 Wi-Fi。
2. `npm run dev` 後，終端機會顯示 `Network: http://192.168.x.x:5173`，在平板瀏覽器輸入這個網址。
   （Windows 防火牆第一次可能會詢問，請允許「私人網路」。）
3. Safari「分享 → 加入主畫面」或 Chrome「加到主畫面」，就像 App 一樣全螢幕開啟。

### 正式版
```powershell
npm run build    # 輸出到 dist/，可放到任何靜態網站（例如 GitHub Pages）
npm run preview
```

## 測試
```powershell
npm test         # 檢查元素資料、題庫、方程式平衡、出題與徽章邏輯
```

## 內容在哪裡改
- `src/data/elements.ts`：118 個元素的資料（中文名、注音、用途、小知識）
- `src/data/units/*.ts`：14 個單元的重點卡片、翻牌配對、題庫
- `src/data/reactions.ts`：方程式平衡題目
- `src/data/compounds.ts`：化學式積木題目

學習進度存在平板瀏覽器的 localStorage，不會上傳到任何地方。
