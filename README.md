# DX輔助助手 (`DX_Helper`)

**這是「DX檔案管理器」App 透過 Shizuku 運作的輔助 APK。** 需搭配 Google Play 版 DX檔案管理器使用。

**`DX_Helper` is the Shizuku companion APK for the DX File Manager app**, used together with the Google Play edition.

> [!IMPORTANT]
> - DX檔案管理器主程式僅透過 **Google Play** 發行。本 GitHub 只發布並**持續維護更新輔助 APK `DX_Helper`**，不提供主程式與原始碼。
> - The main app is distributed only via **Google Play**. This GitHub repository publishes and **continues to update only the `DX_Helper` APK**. No main-app builds or source code are provided here.

---

## 下載 / Download

前往 [GitHub Releases](https://github.com/dx9901mk5/DX_fileManager/releases/latest) 下載 **`DX_Helper-v<version>-release.apk`**（固定簽名，可直接覆蓋更新）。

---

## 用途說明

### 為什麼需要 `DX_Helper`？
受限於 Google Play 商店政策規範，Play 版主程式不請求 `REQUEST_INSTALL_PACKAGES`（安裝未知應用）與 `QUERY_ALL_PACKAGES`（查詢所有已安裝套件）等敏感權限。因此我們將進階系統功能抽離為專屬外掛 **`DX_Helper`**（會驗證呼叫端 App 的簽章），由 GitHub 獨立提供，**完全不影響 Play 版合規性**。

### 安裝後可解鎖的功能
安裝 **`DX_Helper`** 並搭配 **Google Play 版 DX檔案管理器** 後，主程式會自動偵測此外掛並開放以下功能：

1. **讀寫 `Android/data` 與 `Android/obb` 受限系統目錄**：
   - 未安裝外掛時 Play 版側邊欄會自動隱藏系統受限入口；安裝 `DX_Helper` 並授權 Shizuku 後，側邊欄即自動顯示 **`Android/data`** 與 **`Android/obb`** 快速入口，支援完整瀏覽、複製、搬移與刪除操作。
2. **透過 Shizuku 靜默批次安裝 APK**：
   - 在 Play 版長壓或選取 `.apk` 檔案時，功能選單會自動出現 **「透過 Shizuku 靜默安裝 APK」**，免去系統安裝器反覆確認。自 v1.2.6 起，`DX_Helper` 安裝前會顯示一次確認（列出 App 名稱與套件名稱），避免其他 App 偷偷觸發安裝。
3. **已安裝應用程式列表與備份轉發分享**：
   - Play 版側邊欄會自動開放 **「應用程式」** 專區，瀏覽裝置所有已安裝 App 並匯出備份 APK / Split APKs (`.apks`)。
   - `DX_Helper` 本身亦內建 **「應用程式備份與轉發分享」** 介面，可直接搜尋、多選 App 打包後透過系統分享選單選擇 **DX檔案管理器** 儲存至指定資料夾。
4. **外掛自我更新**：
   - `DX_Helper` 啟動時會自動比對 GitHub 最新版本，也可手動點擊「檢查外掛更新 (GitHub)」下載更新。

### Features (English)
- **Access `Android/data` & `Android/obb`**: shortcuts appear in the Play edition sidebar once `DX_Helper` and Shizuku are active.
- **APK installation via Shizuku**: batch install directly from the Play edition context menu. Since v1.2.6, `DX_Helper` asks for one confirmation before installing.
- **Installed apps list & APK backup/share**: unlocks the "Apps" category in the Play edition, plus a standalone "App Backup & Share" screen inside `DX_Helper` (Split APKs `.apks` supported).
- **Self-update**: checks GitHub for new `DX_Helper` versions.
- **Small-window probe (v1.2.7+)**: generates a text report of the device's window settings to help add freeform / pop-up window support for more brands.

---

## 更新說明 / Changelog

- **v1.2.7**：新增「小視窗參數檢測」。透過 Shizuku 讀取裝置的視窗設定並產生文字報告，協助 DX檔案管理器 支援更多品牌的「開新小視窗」。不讀取帳號、檔案或已安裝 App 清單，報告不會自動上傳，由使用者自行分享給開發者。 / Adds a small-window parameter probe; no personal data, nothing uploaded automatically.
- **v1.2.6（安全性更新，建議立即更新 / security update）**：
  - 檔案存取介面改為同時驗證呼叫端的套件名稱與簽章憑證。
  - 透過 Shizuku 安裝 APK 前新增確認畫面，防止其他 App 未經同意觸發安裝。
- **v1.2.5**：啟動時自動檢查最新版本；顯示目前版本與最新版本，下載時顯示進度條、百分比與已下載大小。
- **v1.2.4**：應用程式備份可切換「本機資料夾／Google 雲端硬碟／分享轉發」，並記憶上次使用的路徑。
- **v1.2.3**：應用程式備份清單顯示各 App 桌面圖示。

---

## 參加 DX檔案管理器 Google Play 封閉測試 / Join Closed Testing

1. **步驟 1｜加入測試人員 Google 群組 / Join the tester group**  
   👉 [https://groups.google.com/g/dx-file-manager-testers](https://groups.google.com/g/dx-file-manager-testers)  
   （請使用與手機 Play 商店相同的 Google 帳號 / use the same Google account as your Play Store）
2. **步驟 2｜成為測試人員 / Opt in**  
   👉 [https://play.google.com/apps/testing/com.dx9901mk5.filemanager](https://play.google.com/apps/testing/com.dx9901mk5.filemanager)
3. **步驟 3｜從 Google Play 安裝 / Install from Google Play**  
   👉 [https://play.google.com/store/apps/details?id=com.dx9901mk5.filemanager](https://play.google.com/store/apps/details?id=com.dx9901mk5.filemanager)

---

**開發者 / Developer**：dx9901mk5
