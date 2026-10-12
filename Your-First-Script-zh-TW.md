# 第一支腳本

腳本在電腦上用 VS Code 寫，透過 Wi-Fi 在手機上執行。這頁從安裝擴充套件開始，寫到一支會打開 Android 設定、並點擊畫面上認出的東西的腳本。每一步的細節見 [docs/extension.md](https://github.com/kuomartin/MoonClicker/blob/master/docs/extension.md)，API 見 [docs/lua-api.md](https://github.com/kuomartin/MoonClicker/blob/master/docs/lua-api.md)。

## 腳本是什麼

腳本是手機上的一個資料夾，裡面有 `main.lua`，選填的 `script.json`（名稱、說明、要用的虛擬顯示器），以及用到的模板圖片。

## 1. 安裝擴充套件

需要 VS Code 1.90 以上，手機和電腦在同一個 Wi-Fi 網路。

1. 在 [Releases](https://github.com/kuomartin/MoonClicker/releases) 頁打開最新的 **MoonClicker VS Code Extension**，下載 `moonclicker-script-workbench-<版本>.vsix`。
2. 在 VS Code 的命令選擇區執行 **Extensions: Install from VSIX...**，選擇下載的檔案。

## 2. 在手機上開啟腳本工作台

1. 在 MoonClicker 的「設定 → 關於」連按版本號七下，解鎖「開發人員選項」。
2. 打開「設定 → 開發人員選項」，開啟「腳本工作台（Script Workbench）」，再點「開啟配對模式」。畫面會顯示六位數 PIN 碼，五分鐘內有效。

Android 17 還要在「設定 → 權限與系統功能」允許「區域網路權限」，否則 VS Code 連不進來。

## 3. 連線

1. 在 VS Code 活動列打開 **MoonClicker Scripts**，點「連線到裝置」。
2. 從清單選擇你的手機。找不到時選「手動輸入 IP:port」，輸入手機上「腳本工作台」下方顯示的伺服器位址。
3. 輸入 PIN 碼。
4. 第一次連線時，VS Code 會請你選一個本機資料夾存放這支手機的腳本。選一個空資料夾，它會在目前視窗開啟。手機上每支腳本是其中一個子資料夾，連線期間兩邊的改動會互相同步。

## 4. 建立腳本

點側邊欄標題列的 **New Script**，輸入名稱，例如 `hello`（小寫英數字、`.`、`_`、`-`），它的 `main.lua` 會自動打開。

讓它在背景的虛擬顯示器上跑：打開 `hello/script.json`，改成

```json
{
  "uniqueId": "hello",
  "name": "Hello",
  "display": { "width": 720, "height": 1280 }
}
```

再寫 `main.lua`：

```lua
log("hello from MoonClicker")
app.launch("com.android.settings")
sleep(2000)
```

## 5. 執行

游標在 `main.lua` 裡時按 **F5**。VS Code 會存檔、同步，然後在手機上執行：建立虛擬顯示器並在上面打開設定。日誌顯示在 VS Code「輸出」面板的 **MoonClicker Script Log**。**Shift+F5** 停止執行中的腳本。

## 6. 辨識畫面上的東西

1. 從側邊欄標題列打開 Workbench 面板，它會即時顯示虛擬顯示器的畫面；如果選的是別的顯示器，切換過去。
2. 在設定畫面上框住一個東西，例如搜尋圖示，模板命名為 `search` 並儲存。圖片會存成腳本資料夾裡的 `search.png`，並同步回電腦。
3. 把 `sleep(2000)` 換成：

```lua
local hit = vision.wait("search.png", 5000)
if hit then
    log("找到了", hit.cx, hit.cy)
    input.tap(hit.cx, hit.cy)
else
    log("沒找到")
end
```

4. 再按一次 **F5**。腳本最多等五秒，找到圖示就點下去。

要找文字而不是圖片，先下載 OCR 元件（[執行範例腳本](Run-the-Example-zh-TW)第 1 步），再用 `vision.wait({ text = "搜尋" })`。寫程式之前，可以先在 Workbench 面板對即時畫面測試模板與 OCR。[範例解說](Example-Walkthrough-zh-TW)有一支比較完整的腳本。
