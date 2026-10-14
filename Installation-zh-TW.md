# 安裝

## 需求

- Android 8.0（API 27）以上。建議 Android 10（API 29）以上，較舊的版本部分功能受限。
- [Shizuku](https://shizuku.rikka.app/)：MoonClicker 透過它取得建立虛擬顯示器、注入觸控所需的系統權限。

## 1. 安裝 MoonClicker

打開[最新版 release](https://github.com/kuomartin/MoonClicker/releases/latest)，下載其中一個 APK：

| 檔案 | 適用 |
|---|---|
| `MoonClicker-v<版本>-arm64-v8a.apk` | 近幾年的手機幾乎都是這個 |
| `MoonClicker-v<版本>-universal.apk` | 不確定時選這個；檔案較大，所有裝置都能裝 |
| `x86`、`x86_64` | 模擬器與 x86 裝置 |

安裝時瀏覽器或檔案管理員可能會要求允許安裝未知應用程式。

## 2. 安裝並啟動 Shizuku

依照[官方說明](https://shizuku.rikka.app/zh-hant/guide/setup/)安裝並啟動 Shizuku。步驟依 Android 版本而不同：Android 11 以上可以透過無線偵錯啟動，不需要電腦；更舊的版本每次重新開機後都要用電腦以 adb 啟動一次。建議以 adb 而不是 root 啟動。

## 3. 授權給 MoonClicker

1. 打開 MoonClicker。
2. 「腳本」或「顯示器」頁頂端如果出現「需要授權」，點「授權」並在 Shizuku 的對話框允許 MoonClicker。如果顯示「Shizuku 未啟動」，回到第 2 步。
3. 授權完成後這條提示會消失。之後隨時可以在「設定 → Shizuku」查看狀態。

建議也在「設定 → 權限與系統功能」允許通知權限，每支執行中的腳本都會有一則附停止按鈕的通知。

下一步：[執行範例腳本](Run-the-Example-zh-TW)。
