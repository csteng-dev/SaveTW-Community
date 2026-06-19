# 版本更新與下載

本頁是 SaveTW 的對外發布入口，提供最新版下載、版本更新紀錄，以及發佈格式說明。

---

## 下載最新版

請前往 GitHub Releases 下載最新安裝檔：

- 最新版 Release：`https://github.com/csteng-dev/SaveTW-Community/releases/latest`
- 所有版本：`https://github.com/csteng-dev/SaveTW-Community/releases`

建議只提供使用者以下類型的檔案：

- Windows 安裝程式：`.exe`
- 免安裝壓縮包：`.zip`
- 驗證檔：`SHA256SUMS.txt` 或 `.sha256`

---

## 版本更新紀錄

每次發佈新版本時，請在 Release Notes 中寫清楚以下內容：

- 新增功能
- 修正問題
- 已知問題
- 重大變更或相容性提醒

建議格式：

```text
v1.4.0
- 新增：支援新版素材匯入流程
- 修正：解決部分裝置啟動後閃退問題
- 調整：更新下載頁與版本顯示文字
- 已知問題：某些舊版 Windows 仍需手動安裝系統相依元件
```

---

## 發佈規格

### 版本號格式

建議採用 `v主版號.次版號.修正版` 的格式，例如：

- `v1.0.0`
- `v1.1.0`
- `v1.1.1`

### 檔名格式

建議使用以下規則：

- 安裝程式：`SaveTW-Setup-v1.4.0.exe`
- 壓縮檔：`SaveTW-Portable-v1.4.0.zip`
- 簽章或校驗：`SaveTW-v1.4.0-SHA256SUMS.txt`

### Release 標籤

GitHub Release 標籤請與版本號一致，例如：

- Tag：`v1.4.0`
- Title：`SaveTW v1.4.0`

---

## 發佈流程建議

1. 完成版本測試
2. 更新 Release Notes
3. 上傳安裝檔與校驗檔
4. 將最新版標記為 Latest Release
5. 在首頁同步更新下載連結

---

## 版本公告範本

你可以直接套用以下公告格式：

```text
SaveTW v1.4.0 已發布

更新內容：
- 新增：
- 修正：
- 調整：
- 已知問題：

下載：
https://github.com/csteng-dev/SaveTW-Community/releases/tag/v1.4.0
```
