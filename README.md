# 山集 Android 測試版

這裡只放 **山集 Android App 測試版的安裝檔（APK）**，原始碼不在這裡。正式版之後會上架 Google Play。

## 安裝

1. 用 Android 手機打開 [最新版本](https://github.com/hitobias/shanji-android/releases/latest)，下載 `shanji-<版本>.apk`。
2. 點下載好的檔案安裝。第一次會要求允許瀏覽器或檔案管理員「安裝不明應用程式」，照畫面打開即可。
3. 已經裝過的話，直接安裝新版就會更新，資料會保留。

## 更新

App 每天開啟時會檢查一次是否有新版本，也可以在「設定 → 關於 → 檢查更新」手動檢查。
有新版時會顯示更新內容，按「更新」會下載並確認檔案沒有被更動、簽章與目前的 App 相同，才開啟系統安裝畫面。
檢查更新只連線到 GitHub，不會送出任何個人資料。

從 Google Play 安裝的版本由 Play 商店更新，不會使用這裡的檔案。

## 驗證檔案

每個版本的說明最後有 APK 的 SHA-256，可以用 `shasum -a 256 shanji-<版本>.apk` 比對。
