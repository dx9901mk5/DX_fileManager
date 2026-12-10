# DX檔案管理器 / DX File Manager

**DX檔案管理器正式版已在 Google Play 上架（v2.2.54）！** 專為手機、摺疊機、平板與桌面模式設計：常駐根目錄＋雙檔案分區（平板預設並排、手機流暢滑動切換＋點兩下頁碼分割）、底部頁碼放大鏡來回跨區拖放、雙指多選堆疊飛入、多開自由小視窗、14 種雲端／網路硬碟掛載成資料夾，並完整支援滑鼠操作。

**DX File Manager is live on Google Play (v2.2.54).** Built for Android phones, foldables, tablets, and DeX/Chromebook desktop mode: pinned root panel + dual file panes (side-by-side by default on tablets/foldables; smooth swipe panes + double-tap split on phones), bottom `1 / 2` magnifier cross-pane drag & drop, multi-finger flying-stack selection, resizable floating windows, 14 cloud/NAS mounts, and full mouse support.

### 👉 [從 Google Play 下載 / Get it on Google Play](https://play.google.com/store/apps/details?id=com.dx9901mk5.filemanager)

免費下載，7 天全功能試用（試用期後免費版仍永久保留完整本機檔案管理、`DX_Helper` Shizuku 輔助功能與最多 2 個雲端／區網掛載），進階功能一次買斷，無訂閱、無廣告。支援 Android 10 以上，介面提供繁體中文、簡體中文、英文、日文。
Free download with a 7-day full-feature trial (local file management, `DX_Helper` Shizuku features, and up to 2 cloud/NAS mounts remain free afterward), plus optional one-time unlocks. No subscription, no ads. Android 10+ (English, Traditional/Simplified Chinese, Japanese).

### 影片展示 / Full Feature Showcase (48s)

[![DX File Manager v2.2.54 Showcase](https://img.youtube.com/vi/Us3HqMcJn48/hqdefault.jpg)](https://youtu.be/Us3HqMcJn48)

▶️ **Watch on YouTube (48s)**: [https://youtu.be/Us3HqMcJn48](https://youtu.be/Us3HqMcJn48) — Swipe panes, bottom `1 / 2` magnifier round-trip cross-pane drag, double-tap Top-Bottom / Left-Right split, multi-finger flying-stack drag & drop, and floating windows.

### 截圖 / Screenshots

| 常駐根目錄＋兩個分區 / Pinned root + two panes | 雲端／網路掛載 / Cloud & network mounts | 浮動小視窗 / Floating window |
|---|---|---|
| ![Three-pane layout](images/01_three_pane.jpg) | ![Cloud mounts](images/02_cloud_mounts.jpg) | ![Floating window](images/03_floating_window.jpg) |

### 主要特色 / Highlights
- **常駐根目錄＋0／1／2 雙檔案分區**：左邊固定根目錄與分類；平板與摺疊機展開預設左右並排（點兩下底部「1 / 2」頁碼可切換左右／上下分割），手機則是流暢滑動切換＋點兩下頁碼秒開分割畫面。 / Pinned root panel (0) + two file panes (1, 2): side-by-side by default on tablets/foldables, smooth animated swipe panes on phones, and double-tap the bottom `1 / 2` bar to toggle Left-Right / Top-Bottom split view.
- **頁碼放大鏡來回拖放＆多指飛入堆疊（含完整滑鼠支援）**：手機拖曳檔案到底部「1 / 2」放大鏡停留約 0.4 秒即可翻頁（不放手再移回頁碼還能原路折返）；長按滑過或第二指點選可多選飛入堆疊，亦支援滑鼠框選、Ctrl+點選、直拖與滾輪切頁。 / Hover dragged files over the bottom `1 / 2` magnifier (~0.4s) for round-trip cross-pane switching; long-press sweep or second-finger tap for flying-stack multi-select, plus mouse rubber-band selection, Ctrl+click, direct drag, and wheel page switching.
- **多開小視窗**：平板、摺疊機、桌面模式可同時開多個自由小視窗；把資料夾從小視窗拖到桌面即可建立捷徑。 / Pop out multiple resizable floating windows on tablets, foldables, and desktop mode; drag folders out to the home screen to create shortcuts.
- **雲端與網路硬碟（14 種）＋ 4 款主題配色**：Google Drive、OneDrive、Dropbox、Box、pCloud、Yandex.Disk、MediaFire、S3/MinIO/R2、SMB、FTP、SFTP、WebDAV、Nextcloud/ownCloud。

---

## DX輔助助手 (`DX_Helper`) — Free Shizuku Companion APK

**這是「DX檔案管理器」App 透過 Shizuku 運作的免費輔助 APK。** 需搭配 Google Play 版 DX檔案管理器使用。

**`DX_Helper` is the free Shizuku companion APK for DX File Manager**, used together with the Google Play edition.

> [!IMPORTANT]
> - DX檔案管理器主程式僅透過 **Google Play** 發行。本 GitHub 只發布並**持續維護更新免費輔助 APK `DX_Helper`**，不提供主程式與原始碼。
> - The main app is distributed only via **Google Play**. This GitHub repository publishes and **continues to update only the free `DX_Helper` companion APK**. No main-app builds or source code are provided here.

---

## 下載 DX_Helper / Download DX_Helper

前往 [GitHub Releases](https://github.com/dx9901mk5/DX_fileManager/releases/latest) 下載 **`DX_Helper-v<version>-release.apk`**（免費下載、固定簽名，可直接覆蓋更新 / free download, signed with a fixed key for in-place updates）。

---

## DX_Helper 用途說明 / How `DX_Helper` Works with Shizuku

### 為什麼需要 `DX_Helper`？ / Why a separate companion APK?
- 受限於 Google Play 商店政策規範，Play 版主程式不請求 `REQUEST_INSTALL_PACKAGES`（安裝未知應用）與 `QUERY_ALL_PACKAGES`（查詢所有已安裝套件）等敏感權限。因此我們將進階系統功能抽離為專屬外掛 **`DX_Helper`**（會同時驗證呼叫端 App 的套件名稱與簽章憑證），由 GitHub 獨立免費提供，**完全不影響 Play 版合規性**。
- Google Play policy restricts regular file managers from requesting `REQUEST_INSTALL_PACKAGES` and `QUERY_ALL_PACKAGES`. Advanced Shizuku & package features therefore live in `DX_Helper` on GitHub so the Play Store app stays 100% policy-compliant. `DX_Helper` verifies both the caller's package name (`com.dx9901mk5.filemanager`) and signing certificate, so third-party apps cannot invoke it.

### 安裝後可解鎖的功能（繁體中文）
安裝 **`DX_Helper`** 並搭配 **Google Play 版 DX檔案管理器** 後，主程式會自動偵測此外掛並開放以下功能：

1. **透過 Shizuku 讀寫 `Android/data` 與 `Android/obb` 受限系統目錄**：
   - 安裝 `DX_Helper` 並授權 Shizuku 後，側邊欄自動顯示 **`Android/data`** 與 **`Android/obb`** 快速入口，支援完整瀏覽、複製、搬移與刪除操作。
2. **透過 Shizuku 批次安裝 APK**：
   - 在 Play 版長壓或選取 `.apk` 檔案時，功能選單會出現 **「透過 Shizuku 安裝 APK」**。自 v1.2.6 起，`DX_Helper` 安裝前會顯示一次確認（列出 App 名稱與套件名稱），避免其他 App 偷偷觸發安裝。
3. **已安裝應用程式列表與備份轉發分享（不需 Shizuku）**：
   - Play 版側邊欄開放 **「應用程式」** 專區，可瀏覽所有已安裝 App 並匯出備份 APK / Split APKs (`.apks`)；`DX_Helper` 亦內建獨立 **「應用程式備份與轉發分享」** 畫面。
4. **外掛自我更新（不需 Shizuku）**：
   - `DX_Helper` 啟動時會自動比對 GitHub 最新版本，也可手動點擊檢查下載更新。

### Unlocked Features (English)
1. **Read & write `Android/data` and `Android/obb` (via Shizuku)**: Once `DX_Helper` is installed and granted Shizuku permission, both folders appear in DX File Manager's sidebar for full browse, copy, move, and delete operations on Android 11+.
2. **Batch APK installation (via Shizuku)**: Select one or more `.apk` files in DX File Manager to install them through Shizuku. `DX_Helper` prompts once with the target app name and package name before installing.
3. **Installed apps manager & APK / `.apks` backup (no Shizuku needed)**: Unlocks the "Apps" category in DX File Manager to export installed apps (including Split APKs as `.apks`), plus a standalone "App Backup & Share" screen inside `DX_Helper`.
4. **Update check (no Shizuku needed)**: Compares against the latest GitHub release on launch or manually.

---

## 更新說明 / Changelog

- **v1.2.8**：開啟 R8 程式碼最佳化與資源精簡（APK 由 `41.0 MB` 縮減至 **`2.15 MB`**）並補強無邊框透明系統列相容性。 / Enabled R8 optimization & resource shrinking (`41.0 MB` → **`2.15 MB`**) and improved edge-to-edge system bar compatibility.
- **v1.2.7**：新增「小視窗參數檢測」。透過 Shizuku 讀取裝置的視窗設定並產生文字報告，協助 DX檔案管理器 支援更多品牌的「開新小視窗」。不讀取帳號、檔案或已安裝 App 清單，報告不會自動上傳，由使用者自行分享給開發者。 / Adds an optional window-mode parameter diagnostic report via Shizuku; reads no personal data and never uploads automatically.
- **v1.2.6（安全性更新，建議立即更新 / security update）**：
  - 檔案存取介面改為同時驗證呼叫端的套件名稱與簽章憑證。 / Verifies both caller package name and signing certificate.
  - 透過 Shizuku 安裝 APK 前新增確認畫面，防止其他 App 未經同意觸發安裝。 / Adds a confirmation dialog before Shizuku APK installation.
- **v1.2.5**：啟動時自動檢查最新版本；顯示目前版本與最新版本，下載時顯示進度條、百分比與已下載大小。
- **v1.2.4**：應用程式備份可切換「本機資料夾／Google 雲端硬碟／分享轉發」，並記憶上次使用的路徑。
- **v1.2.3**：應用程式備份清單顯示各 App 桌面圖示。

---

## 下載 DX檔案管理器 / Get DX File Manager

👉 [https://play.google.com/store/apps/details?id=com.dx9901mk5.filemanager](https://play.google.com/store/apps/details?id=com.dx9901mk5.filemanager)

---

**開發者 / Developer**：dx9901mk5
