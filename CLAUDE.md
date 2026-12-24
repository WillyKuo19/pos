# 小店 POS — 專案說明（給 Claude Code）

類似 iCHEF 的餐廳 POS，網頁版，給自己（或朋友）的一家店使用。介面和註解都用繁體中文。

## 已定案的需求
- 使用情境：內用、先吃後付，有桌位。
- 設備：1 台 iPad（用 Star webPRNT Browser App 打開）、1 台 Star mC-Print3 出單機，型號 **MCP31L**（有 USB 和 LAN，沒有藍牙），目前裝 **58mm 紙**。
- 出單方式（`settings.printMode`）：
  - `direct`（預設）：iPad 用 USB 線直連，在 Star webPRNT Browser 裡送到 `https://localhost:8001/StarWebPRNT/SendMessage`，由官方函式庫轉給 App 內建通道。不在這個 App 裡時自動變成預覽。
  - `lan`：備用，直接送到 `http(s)://<印表機IP>/StarWebPRNT/SendMessage`。沒填 IP 時變成預覽。
  - `preview`：只顯示單據，不印。
- 資料：只存在 iPad 的 localStorage（key `pos.v1`），沒有後端；靠匯出／匯入 JSON 備份。
- 出單時機：送單時印廚房單（加點只印新加的品項，標【加點】；退菜印【退菜】單；桌位圖的「清空桌子」可整桌取消，不算營業額），結帳時印收據。
  - 廚房單：最上方用反白特大字印桌號。
  - 收據：只印店名。
- 付款：現金（含找零計算、可開錢櫃）、信用卡（只記錄付款方式，不串接刷卡機）。
- 分帳：`splitBill()` 選品項和數量 → `payOrder(o, part)` 收款，剩下的留在 `S.open`，可分次結。每一份是獨立的 `S.closed` 紀錄（各算一單、可單獨補印／作廢），帶 `split`（序號，`recNo()` 顯示成 #03-1）和 `orderId`（原訂單 id）；訂單用 `splitN` 記已分幾份。整桌的固定金額折扣留到最後一份，% 折扣每份都會帶入。
- 不開統一發票。
- 預設內容：`DEFAULTS`（店裡實際的菜單、口味、桌位、設定），只給新裝置和「全部重設」用。Repo 是公開的，不可放營業紀錄或出單機 IP。
- 菜單：分類、品項、口味／加料群組（必選或可不選、單選或複選、可設定加價）、備註、售完開關。
- 桌位圖：分區域。
  - 可以拖曳移動，也可以縮放（拖右下角的圓點或用滑桿），圓桌保持正圓。
  - 位置和大小以畫布百分比儲存，畫布固定 16:10。
- 報表：日營業額、現金和信用卡分開、折扣、品項銷量；可補印、作廢訂單、印日結單。
- 關帳：把上次關帳之後的已結帳訂單結成一筆，存在 `S.closings`（金額快照），訂單標上 `closingId` 後不能在報表頁作廢，要用 `closingEdit()` 調整（改付款方式、折扣、作廢／恢復、零用金、實點、備註），會重算金額，第一次的數字留在 `c.orig`。現金差額＝實點－零用金－現金營收。後台「關帳紀錄」可查看、補印。
- UI 風格：液態玻璃（backdrop-filter 毛玻璃加高光）、帶彈性的滑動指示（`.lens` 加 `data-lens`）、View Transitions 換頁過場，有 CSS 動畫備援。

## 檔案
- `index.html`：全部程式都在這裡（原生 JS，沒有框架、沒有建置步驟）。
  - 主要區塊：資料與 seed／migrate → 共用 UI（modal、toast）→ 出單（官方 Builder／Trader、預覽）→ 各畫面的 render 函式 → `ACT` 事件表。
- `star/`：Star 官方 webPRNT SDK 1.10.0 原檔。授權規定不能修改，也要保留版權標示。
- `sw.js`：network-first 離線快取。**每次發布新版要把 `CACHE` 版號加 1**（目前是 `pos-v8`）。
- `manifest.webmanifest`、`icon-*.png`：PWA 用。
- `README.md`：給店家的安裝與操作說明（GitHub Pages、iPad 加入主畫面、出單機 HTTPS 憑證）。

## 慣例
- 狀態放在全域 `S`（會存檔）和 `V`（畫面狀態）。改資料後呼叫 `save()` 再 `render()`。
- 換頁要包在 `navigate(() => {...})` 裡，才會有過場動畫。
- 資料結構改版時，在 `migrate()` 補上舊資料的轉換，不能讓使用者的舊資料壞掉。
- 出單內容用 `J.txt/J.align/J.feed/J.cut/J.drawer` 組成 job，再交給 `printJob(job, label)`。走哪條路由 `printRoute()` 決定。
- 不要用 `alert/confirm/prompt`，用 `modal`／`ask`。列印時 `busy()` 會蓋住畫面防連按（Star 官方建議）。
- 一行字數看 `settings.cols`（`paperCols()`）：58mm 紙 32（預設），80mm 紙 44 或 48。中日韓全形字算 2 格（`cw()`）。
- 置中、換行、大字縮小都由 `layout()` 處理，不要用出單機的置中：它照自己的列印寬度算（實測一行 44 字），紙較窄時會印到紙外。

## 尚未驗證／待辦
- [x] 實機（iPad＋MCP31L，USB 直連）可以出單，UTF-8 中文、放大、反白正常（2026-12-22）。
- [ ] 還要在實機驗證：
  - 58mm（32 字）排版左右是否完整；
  - 切紙和開錢櫃是否正常；
  - 缺紙、開蓋、拔線時，錯誤訊息是否正確；
  - Star webPRNT Browser 裡能不能匯出備份檔（不行會改成複製文字），關掉 App 後資料是否還在，斷網時能不能開啟。
- [ ] 在較舊的 iPad 上檢查毛玻璃的效能；太卡的話，把 `.item` 的 backdrop-filter 拿掉。
- [x] 部署：GitHub Pages（https://willykuo19.github.io/pos/ ）。
