# Mini Taiwan

**照著時刻表，在 3D 地圖上看台灣的列車一分一秒地跑。**

捷運、輕軌、高鐵和台鐵，都在同一張地圖上移動。你可以加快時間、跳到尖峰時段，或跟著一班車走。
用瀏覽器就能看，免費，不必註冊。

### [▶ 打開地圖](https://mini-taiwan-learning-project.itsmigu.com/)

第一次載入約需 30 秒。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/mini-taiwan-learning-project/issues)

[![列車沿著台北的捷運和鐵路移動](screenshots/taipei-trains.gif)](https://mini-taiwan-learning-project.itsmigu.com/)

## 從一條捷運線開始

2025 年 12 月，Migu 受 [Mini Tokyo 3D](https://github.com/nagix/mini-tokyo-3d) 啟發，把一條台北捷運線放上地圖，想學會它是怎麼做的。後來路線越加越多，涵蓋了台灣主要的軌道系統。

這個想法之後長成 [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse)，加入飛機、船舶、天氣和更多資料。這個專案則專心做列車。

## 地圖上有哪些車

| 地區 | 系統 |
|---|---|
| 雙北和桃園 | 台北捷運、新北環狀線、三鶯線、桃園機場捷運、安坑輕軌、淡海輕軌、貓空纜車 |
| 台中 | 台中捷運綠線 |
| 高雄 | 高雄捷運紅線和橘線、環狀輕軌 |
| 全台 | 台灣高鐵、台鐵幹線和支線 |

## 你可以做什麼

- **控制時間**：用 1 到 300 倍速播放一天，或把時間軸拉到任何時刻。
- **選日期**：高鐵和台鐵可以看指定日期的班次。
- **跟著列車走**：先暫停，再點一班車，地圖會跟著它移動。
- **切換 2D 和 3D**：3D 模式下，列車是軌道上的方塊。
- **切換城市**：台北、台中、高雄、花蓮、台東。
- **挑選路線**：只顯示你想看的路線。
- **換外觀**：八種地圖樣式，包括衛星影像，以及會跟著時間變化的一種。

## 使用前請先知道

- **列車位置是估算的。** 我們依時刻表推算，所以看不到誤點或停駛。
- **部分時刻表是近似值。** 例如三鶯線使用試營運的班距。
- 請不要用這張地圖安排行程，班次以營運單位公告為準。

## 運作方式

每條軌道是地圖上的一條線，每個車站在線上都有固定位置。網站會查出列車此刻在哪兩站之間，再依經過的時間，按比例把它放在軌道上。

資料格式、列車動畫和各系統的做法，請看[技術文件](docs/TECHNICAL.md)。

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22 以上版本，以及 [Mapbox 金鑰](https://account.mapbox.com/access-tokens/)。

1. 下載程式碼並安裝套件。

   ```bash
   git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-learning-project.git
   cd mini-taiwan-learning-project
   npm ci
   cp .env.example .env
   ```

2. 打開 `.env`，把 Mapbox 金鑰填進 `VITE_MAPBOX_TOKEN`。
3. 啟動網站，再打開 <http://localhost:5173>。

   ```bash
   npm run dev
   ```

軌道和捷運時刻表都在這個 repo 裡。指定日期的班次來自資料庫，這部分沒有公開。

使用 React、TypeScript、Vite、Mapbox GL JS 和 Three.js 製作。

## 感謝

- nagix 的 [Mini Tokyo 3D](https://github.com/nagix/mini-tokyo-3d)：這個專案的靈感來源。
- ericyu 的 [TaipeiMetroTimeTable](https://github.com/ericyu/TaipeiMetroTimeTable) 和 TaipeiMetroRouteInfo：台北捷運的時刻表和路線。
- [TDX 運輸資料流通服務](https://tdx.transportdata.tw/)：軌道、車站和時刻表。

## 授權

這個 repo 目前還沒有授權條款。你可以閱讀程式碼；如果想拿去使用，請[先詢問](https://github.com/ianlkl11234s/mini-taiwan-learning-project/issues)。資料依各來源的規定使用。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
