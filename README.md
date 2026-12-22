# 小店 POS v1：安裝與設定說明

單台 iPad 用的內用 POS。iPad 用 USB 線直接連接 mC-Print3（MCP31L），透過 Star webPRNT Browser 這個 App 印廚房單和收據。

## 資料夾裡的檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 主程式（全部功能都在這個檔） |
| `star/` | Star 官方 webPRNT SDK 1.10.0 的函式庫（原檔，請勿修改）和授權條款 |
| `sw.js` | 讓 App 斷外網也能開啟（只對 Safari 有效，見「目前的限制」） |
| `manifest.webmanifest`、`icon-*.png` | 讓 iPad 能「加入主畫面」，像 App 一樣全螢幕開啟 |

---

## 第一步：放上網路（GitHub Pages，免費）

iPad 要用 HTTPS 網址打開。

1. 到 GitHub 建一個新的 repository，例如 `my-pos`。
2. 把這個資料夾裡的所有檔案上傳到 repository 的最上層。
3. 進入 repository 的 **Settings → Pages**，Source 選 `main` branch，按 Save。
4. 等一兩分鐘，就會得到一個網址，例如 `https://你的帳號.github.io/my-pos/`。

> 用 Claude Code 的話，直接說「把這個資料夾推到 GitHub 並開啟 GitHub Pages」就可以。

## 第二步：用線連接 iPad 和出單機

1. 出單機接上電源並開機。
2. 用 USB 線把 iPad 接到出單機的 **USB-A 2.4A（Lightning - USB）** 孔：
   - Lightning 接頭的 iPad：Lightning 轉 USB-A 線，要 **MFi 認證**，2 公尺以內。
   - USB-C 接頭的 iPad：USB-C 轉 USB-A 線，支援 USB 2.0 以上、3A 以上，2 公尺以內。
3. 線材和機型的說明以 Star 官方為準：https://www.star-m.jp/products/s_print/mcprint3/selection_guide/en/

> MCP31L 沒有藍牙，直接連接只能用 USB 線。

## 第三步：安裝 Star webPRNT Browser

1. 在 iPad 的 App Store 安裝 **Star webPRNT Browser**（免費）：https://apps.apple.com/app/id854408228
2. 打開它的設定，選擇用 USB 連接的 mC-Print3，並把起始網址設成 POS 的網址。
3. **之後一律用 Star webPRNT Browser 打開 POS**。
   - 重要：Safari、主畫面圖示、Star webPRNT Browser 的資料各自分開。
   - 之前已經在 Safari 或主畫面設定過菜單的話：先在那邊「匯出備份」，再到 Star webPRNT Browser 裡「從備份還原」。
4. 列印時不要切到別的 App，否則可能印到一半停住。

### 測試列印
1. 打開 App → **後台 → 設定與備份**。
2. 「出單方式」選 **直接連接 iPad（Star webPRNT Browser）**，下面要顯示「✓ 目前在 Star webPRNT Browser 裡」。
3. 按 **測試列印**。
   - 右邊被切掉或多換一行：在「紙張寬度」選字數少一點的。58mm 紙選 32 字，80mm 紙選 44 或 48 字。測試單上左右兩條直線都看得到才對。
   - 中文印成亂碼：把「文字編碼」換成另一個選項再試。
   - 顯示「連不到出單機」：檢查電源、USB 線，以及 Star webPRNT Browser 設定裡選的出單機。

> **預覽模式**：「出單方式」選預覽，或是不在 Star webPRNT Browser 裡打開時，每次出單只會在螢幕上顯示單據長相，**不會真的印**。沒有出單機也能先熟悉整個流程。

### 備用：改走網路（區網）
出單機也可以接網路線，在「出單方式」選「網路」並填 IP（出單機關機後按住進紙鍵開機，自我測試單第二張倒數第三行就是 IP）。POS 放在 HTTPS 網址上，所以出單機也要開 HTTPS，並讓 iPad 信任它的憑證，步驟見官方手冊：https://star-m.jp/products/s_print/sdk/webprnt/manual/en/_sampleProgram.htm

---

## 日常操作

- **點餐**：點桌子 → 點品項（有口味或加料的品項會跳出選擇）→ **送單**，印出廚房單。
  - 同一桌再加點，只會印新加的品項，單據上會標示【加點】。
- **退菜**：已送出的品項按「退菜」，會印一張【退菜】單給廚房。
- **換桌**：點餐畫面右上角。
- **排桌位**：後台 → 桌位圖。
  - 按住桌子拖曳來移動。
  - 點一下桌子後，拖曳右下角的綠色圓點就能縮放，也可以用下方的滑桿微調。點空白處或按「完成」取消選取。
  - 「全部縮小／全部放大」會一次調整這一區所有的桌子。
- **結帳**：可以打折（折金額或打 % off）。選現金或信用卡，現金會自動算找零，完成後印收據。
  - 有接錢櫃的話，現金結帳會自動開錢櫃。
- **報表**：看每天的營業額、現金和信用卡小計、品項銷量。可以補印收據、作廢訂單、列印日結單。
- **關帳**：打烊後到報表頁按「關帳」，填零用金和實際點到的現金，會自動算差額、印關帳單，並存到「後台 → 關帳紀錄」，之後隨時可以查看或補印。
  - 範圍是上次關帳之後的所有訂單，所以營業過半夜也會算在同一次。
  - 還沒結帳的桌會算到下一次。關帳後的訂單不能再作廢。
- **備份**：報表頁或設定頁按「匯出備份」，存到「檔案」或雲端；如果跳出文字視窗，就按「複製」貼到「備忘錄」保存。檔案傳不過去時，改用設定頁的「複製備份文字」，在另一台按「貼上備份文字」。**建議每天日結時備份一次**。

## 目前的限制（v1）

- 在 Star webPRNT Browser 裡，離線快取可能無法使用。iPad 需要有網路才能打開 POS；打開後斷網仍可點餐和出單，但不要重新整理。
- 資料只存在一台 iPad，多台 iPad 之間不會同步。
- 不開統一發票，只印收據。
- 信用卡只記錄付款方式，不串接刷卡機。
