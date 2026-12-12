# 劉羽軒｜個人簡歷與作品集網站 (Portfolio & Resume)

GitHub Pages 網址：https://liuyuxian724.github.io/Daimao-web/

## 專案特色
* **個人簡介與跨領域歷程**：呈現醫學資訊學系背景、高中數位學習實驗班經歷、音樂社團領導與競賽成果。
* **響應式網頁設計 (RWD)**：支援桌機（左側固定導覽列）、平板（`<= 1180px` 置中上方導覽列）與手機（單欄自適應排版）。
* **互動與主題切換**：支援深色／淺色模式切換、作品與經歷分類篩選、打字機動態標語與彩紙互動彩蛋。

## Git / GitHub 版本控制實作流程
* **分支與 Pull Request**：透過分支進行版面微調與文件補充，並發起 Pull Request 合併回 `main`。
* **版本回覆 (Revert)**：演練使用 `git revert` 還原指定提交並保留完整歷史紀錄。
* **A/B 測試**：針對不同排版與視覺呈現進行比較測試並記錄最佳方案。
* **GitHub Pages 部署**：透過 `main` 分支自動部署靜態網頁。

## Git / GitHub 版本控制實作流程
* **分支與 Pull Request**：透過 `fix/tablet-center` 分支修正平板版面置中與補充專案文件，並發起 Pull Request 合併回 `main`。
* **版本回覆 (Revert)**：演練使用 `git revert` 還原指定測試提交（`db7163f`），安全復原內容並保留完整歷史紀錄。
* **A/B 測試**：建立 `ab-test/version-a` 與 `ab-test/version-b` 雙分支進行字體視覺風格對照測試，最終採用 Version A 作為正式版。
* **GitHub Pages 部署**：透過 `main` 分支自動部署靜態網頁。

## A/B 測試紀錄（字體視覺風格）
* **Version A（`ab-test/version-a` — 最終採用）**：標題採用 `Silkscreen` 搭配繁中點陣字型 `Cubic 11`，內文使用 `Noto Sans TC`，能突顯個人網站的科技感與數位創作特色。
* **Version B（`ab-test/version-b` — 對照測試）**：標題改為圓潤無襯線字型 `Quicksand` 搭配開源粉圓體 `jf-openhuninn`，整體偏向柔和日系風格，但辨識度與個人風格張力不如 Version A 鮮明，故正式版保留 Version A。