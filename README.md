# Kotlin Homework 5

113360106 陳柏安

應用軟體設計實習 Kotlin-Homework5，程式碼取自課程教材
[taipeitechmmslab/MMSLAB-Android-Kotlin](https://github.com/taipeitechmmslab/MMSLAB-Android-Kotlin)。

| 資料夾 | 章節 | 內容 |
| --- | --- | --- |
| `Lab15` | Chapter 15 SQLite | 圖書管理系統：以 SQLiteOpenHelper 建立資料表，對書名與價格做新增、修改、刪除、查詢 |
| `Lab16_1` | Chapter 16 ContentProvider | 圖書管理主系統：與 Lab15 相同的資料庫，並透過 ContentProvider 開放給其他 App |
| `Lab16_2` | Chapter 16 ContentProvider | 圖書管理從系統：透過 ContentResolver 存取 Lab16_1 的資料 |
| `Lab17` | Chapter 17 網路應用程式 | 空氣品質查詢系統：以 OkHttp 呼叫 API，Gson 解析 JSON，AlertDialog 顯示臺北市各測站狀態 |

## 與教材的差異

- 建置設定改為 AGP 9.4.1、Gradle 9.6.0、compileSdk / targetSdk 37，讓專案能在目前的 Android Studio（內建 JDK 25）直接編譯。
- Lab15、Lab16_1：修改、刪除、查詢的 SQL 改用參數化查詢（`?` 佔位符號），書名含單引號（例如 `It's Java`）也能正常處理，並避免 SQL Injection。
- Lab16_1 ContentProvider：`update()`、`delete()`、`query()` 的條件改用 selectionArgs 傳入書名。
- Lab17：以 `response.use {}` 確保連線關閉，HTTP 錯誤或 JSON 解析失敗時改為顯示提示訊息，而不是讓 App 閃退。

## 執行方式

用 Android Studio 分別開啟各 Lab 資料夾，Sync 後執行即可。Lab16_2 需要先安裝並開啟過 Lab16_1。

## 測試環境

- Android Studio（內建 JDK 25）
- Android 模擬器 Medium Phone API 37
