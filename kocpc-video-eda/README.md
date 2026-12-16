# 電腦王阿達影片 EDA 探索分析（PWA）

電腦王阿達 YouTube 頻道公開長影片的探索性資料分析（EDA）互動儀表板，打包為 PWA，可安裝到手機／桌面、離線開啟。

- 固定連結（GitHub Pages）：https://ccwu0918.github.io/kocpc-video-eda/
- 目前版本：v1.0.0（資料快照 2026-12-15，1,017 支影片；CSV 每日更新，儀表板為快照，更新時發新版）
- 資料來源：頻道「影片」分頁公開長影片（不含 Shorts 與直播），欄位 `video_id, title, publish_date, duration_sec, views, likes, comments, url`，抓不到的欄位留空不猜測。

## 內容

依 EDA 六步驟組織：初步檢視、缺失值與重複值、單變數分佈、雙變數關係、交叉分析與相關性、彙整觀察與假設。支援日期／觀看／關鍵字篩選、IQR 離群篩選、可排序明細表與 CSV 下載。

## 檔案

- `index.html` — 儀表板本體（資料內嵌，單檔）
- `manifest.webmanifest` — PWA manifest
- `sw.js` — service worker（離線快取，版本號與發版同步）
- `icons/` — SVG 圖示（一般與 maskable）

## 版本管理

每次資料或內容更新都是一個 commit 並打上版本標籤（v1.0.0 起），可在 GitHub 上查看歷史與回復舊版。發新版時記得同步更新 `sw.js` 的 `VERSION`，讓已安裝的 PWA 抓到新快取。
