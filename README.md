# SkyWing

光遇（Sky: Children of the Light）的輔助小工具，Windows 專用。

## 功能

- **自動撿光翼**：F 對準光之翼時自動按 F，撿到之後呼喊兩次（按鍵可改）。同一個光翼只喊一次。
- **自動接受好友互動**：白名單裡的好友對你發起勾選過的互動時自動接受。你在別的視窗時會跳 Windows 通知，可選擇「只提示」或「幾秒後自動切窗處理」。
- **自動更新**：開啟時自動檢查新版並更新。

## 安裝

到 [Releases](../../releases/latest) 下載 `SkyWing.zip`，解壓縮後執行 `SkyWing.exe`。

設定存在 `%APPDATA%\SkyWing\config.json`，更新不會動到它。

## 運作方式

只用 `ReadProcessMemory` 讀遊戲記憶體，**不注入、不修改遊戲、不碰網路封包**。按鍵透過 SendInput 送出，所以遊戲必須在前景才會生效。

完整原始碼附在發佈的資料夾裡（`原始碼/`），可以自行核對。
