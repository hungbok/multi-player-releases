# MultiPlayer

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/icon.png" width="112" alt="MultiPlayer"></p>

[下載](https://github.com/hungbok/multi-player-releases/releases/latest) · [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

同時顯示 2 到 8 個影片，並以**完全相同的影格**進行比較的 Windows 程式。適合將編碼後的影片與原片對照，或找出不同版本之間哪裡發生了怎樣的變化。開發者：**HungBok**。

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/main-zh-Hant.png" width="820" alt="MultiPlayer 視窗"></p>

## 功能

- **絕不錯位**：所有影片一次繪製。只要有一個尚未就緒，全部都會等待，因此可能變慢，但不會彼此錯開。可依**時間**或**影格編號**對齊，也支援影格率不同或可變影格率（VFR）的影片。
- **拖放**：拖到影片上會取代該影片；拖到視窗邊緣或兩個影片之間，則會在那裡新增一個位置（最多 8 個）。放在左、右、上、下哪一側決定了排列方式，放開前會顯示將要放入的位置。拖曳名稱可移動影片，拖曳影片之間的線可調整大小。
- **三種檢視**：並排；兩個影片重疊並用線分割；只放大一個並用數字鍵切換。縮放和移動對所有影片同時生效。
- **差異**：只顯示與基準影片不同的部分，可放大 1 到 32 倍，以原色或熱圖顯示。
- **場景比較**：像比較兩份文件那樣，從頭到尾比較兩個影片，找出哪一段與哪一段**一致**，哪些場景是**新增**、**刪除**、**順序改變**或**內容有變化**的。清單顯示每一段的時間和小圖，下方的示意圖用色帶連接兩個影片中相同的場景。點擊或按 `N` 鍵即可跳轉。即使是字幕中一個詞那樣的小變化，也能與畫質下降區分開來。
- **依相同場景對齊播放**：即使某個版本缺少或移動了場景，相同的場景也會並排顯示。某個影片沒有的場景中，該影片會留空等待。
- 比較在背景進行。期間可以照常播放、移動或開啟其他影片，結果會儲存下來，下次立即顯示。
- **數值**：顯示每一影格的 PSNR 和 SSIM（亮度，與 FFmpeg 相同的方法）、影格類型（I/P/B）和大小、位元率。
- **單獨與整體**：每個影片都有自己的播放列，可以單獨移到其他畫面。這樣對好的間隔，在用下方的**全部**播放列移動所有影片時也會保持不變。按住 `Shift` 拖曳或滾動滾輪可逐格移動，**全部對齊**可恢復。
- **隱藏介面**：按 `H` 後只剩影片，此時儲存的畫面也不含介面。`Ctrl+Shift+S` 隨時都可儲存不含介面的畫面。
- **自訂快速鍵**：在設定的**快速鍵**中可變更或新增所有按鍵。
- 支援區間循環、0.1 至 4 倍速、選擇要收聽的影片和音軌、將畫面或單一影格儲存為 PNG、全螢幕。
- 支援 MP4、MKV、MOV、AVI、WebM、TS 等 FFmpeg 可讀取的格式，以及 H.264、HEVC、AV1、VP9、ProRes 等編碼。由顯示卡解碼，顯示卡不支援的格式由 CPU 處理。HDR 會調整為適合一般螢幕。
- **接續上次**：記住開啟的影片和位置、視窗的大小和位置、各影片的大小以及所有設定，下次以相同狀態開啟。
- 支援 5 種語言（繁體中文、簡體中文、英語、日語、韓語）。

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/scenes-zh-Hant.png" width="820" alt=""></p>

<p align="center"><img src="https://raw.githubusercontent.com/hungbok/multi-player-releases/main/assets/split-en.png" width="820" alt=""></p>

## 安裝

1. 需要 64 位元 Windows 10（1809）或 11。
2. 從 [Releases](https://github.com/hungbok/multi-player-releases/releases/latest) 下載並執行 `MultiPlayer-Setup-x.y.z.exe`。僅為目前使用者安裝，不需要系統管理員權限。
3. 由於沒有程式碼簽章，可能會出現 SmartScreen 提示，請選擇**其他資訊 → 仍要執行**。請只使用本頁面提供的檔案。

## 更新

程式在啟動時和每 4 小時檢查一次新版本，並提前從本頁面下載（可在設定中關閉）。點擊視窗上方的**重新啟動以更新**可立即更新，否則會在關閉程式時靜默安裝。下載的檔案會用 SHA-256 驗證。

## 快速鍵

以下為預設按鍵，可在**設定 → 快速鍵**中變更。

| 按鍵 | 作用 |
| --- | --- |
| `Space` | 播放 / 暫停 |
| `← →` | 1 影格（Shift 10 影格，Ctrl 5 秒） |
| `1 … 8, Tab` | 選擇影片 |
| `Q / W / E` | 並排 / 重疊 / 單個 |
| `D` | 與基準影片的差異 |
| `A, N, Shift+N` | 場景比較、下一處差異、上一處差異 |
| `S` | 依相同場景對齊播放 |
| `R` | 將所選影片設為基準 |
| `, .` | 僅將所選影片逐格移動 |
| `T` | 切換依時間 / 依影格對齊 |
| `B` | 顯示 / 隱藏每個影片的播放列 |
| `滾輪, Z, 0` | 縮放、原始大小、符合 |
| `[ ] \` | 區間開始、結束、取消 |
| `I` | 影片資訊 |
| `Ctrl+G` | 前往時間或影格 |
| `Ctrl+S` | 儲存畫面（`Ctrl+Shift+S`：不含介面） |
| `H` | 隱藏介面（按 `Esc` 恢復） |
| `F11` | 全螢幕 |

## 隱私

影片只在本機處理。唯一的網路連線是檢查更新，會讀取 GitHub 上的一個小檔案。與其他下載一樣，GitHub 可以看到你的 IP 位址。設定儲存在 `%APPDATA%\MultiPlayer`。場景比較的結果儲存在 `%LOCALAPPDATA%\MultiPlayer`，可在設定中刪除。

## 須知

- 多個 4K 影片會佔用大量顯示記憶體。顯示卡忙於其他工作時，在設定中關閉硬體解碼或選擇其他顯示卡可能更快。
- 場景依亮度比較。亮度相同而僅顏色不同的變化可能會漏掉；裁切方式不同的版本（例如去掉了黑邊）之間可能找不到相同的場景。
- 尺寸不同的影片會依基準影片的尺寸進行比較。
- 不使用 Dolby Vision 資訊，因此 Profile 5 影片的顏色會顯示不正確。
- 所含開放原始碼軟體的授權見安裝資料夾中的 `THIRD-PARTY-NOTICES.txt`。
