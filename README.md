# TripGO 旅遊規劃（Windows 版）

在地圖上排每天的行程：加景點、用箭頭接出順序、設定交通方式，開車和走路會自動沿道路算出路線與時間。也可以下載離線地圖，出國沒網路時一樣能看。

![TripGO 畫面](docs/screenshot.png)

## 下載

到 **[Releases](../../releases/latest)** 下載 `TripGO-v0.1.0-win-x64.zip`。

1. 把壓縮檔解壓縮到你想放的地方，例如 `D:\TripGO`。不要放在 `C:\Program Files`。
2. 雙擊 `TripGO.exe` 開啟。已經內含執行環境，不用另外安裝 .NET。
3. 第一次開啟時，Windows 可能顯示「Windows 已保護您的電腦」，請按「**其他資訊**」→「**仍要執行**」。這是因為程式沒有付費的數位簽章。

## 系統需求

- Windows 10 / 11（64 位元）
- Microsoft Edge WebView2 Runtime：Windows 11 已內建；Windows 10 若開啟時提示找不到，請到微軟官網下載「WebView2 Runtime」。

## 主要功能

- 多個旅遊專案，每天一個分頁，景點可加說明和照片
- 箭頭排順序，交通方式可選開車、走路、大眾運輸、渡輪、飛機
- 搜尋地名，或直接貼上 Google 地圖的座標、網址
- 全程總覽、所有旅行的足跡地圖
- 長按景點可用 Google 地圖導航
- 下載離線地圖（專案範圍、畫面範圍或全球）
- 每個專案是一個 `.tripgo.json` 檔，放在 `TripGO.exe` 旁的 `project` 資料夾，備份、分享都很方便

詳細操作請看壓縮檔裡的 `manuals\使用手冊.pdf`。

## 和 iPhone／iPad 同步（iCloud）

> 要等 iPhone／iPad 版 TripGO 推出 iCloud 同步後才能使用。在那之前，請用專案檔匯出／匯入。

電腦版和 iPhone／iPad 版可以透過 iCloud 雲碟共用同一批行程，不用手動傳檔。需要：

1. 電腦安裝 **iCloud for Windows**（Microsoft Store 搜尋「iCloud」）。
2. 電腦的 iCloud for Windows **登入和 iPhone／iPad 相同的 Apple ID**。
3. 兩邊都打開 **iCloud 雲碟**：電腦在 iCloud for Windows 勾選「iCloud 雲碟」；iPhone／iPad 在「設定 › [你的名字] › iCloud」打開「iCloud 雲碟」，並允許 TripGO 使用 iCloud。

設定好後，先在 iPhone／iPad 開一次 TripGO，等 iCloud 同步完，再重新開啟電腦版 TripGO，它就會自動改用 iCloud 裡的 TripGO 資料夾。沒有安裝 iCloud 的電腦照樣可以使用，只是不會同步。詳細說明見使用手冊 2.4 節。

## 更新程式

下載新版後，只要替換 `TripGO.exe`、`web`、`manuals`，**保留 `project`（你的行程）和 `map`（離線地圖）**。

## 使用的免費服務

地圖 © [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者；地名搜尋使用 Nominatim；路線計算使用 OSRM；離線地圖使用 Protomaps。
