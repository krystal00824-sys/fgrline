# LINE 官方帳號成效 BI

單一檔案的儀表板（`index.html`），資料來源是 Google 試算表「LINE_BI_主資料表」。

## 架構

```
LINE 原生後台 / 漸強 / LINE 廣告後台 / CRM
        │  每週一匯出、貼上（只放彙總數字，不放個資）
        ▼
Google 試算表「LINE_BI_主資料表」（唯一資料來源）
        │  頁面開啟時直接讀（gviz CSV）
        ▼
GitHub Pages：index.html（期間篩選、比較、六大來源、推播、廣告、活動）
```

## 第一次設定

1. 把 `LINE_BI_主資料表.xlsx` 上傳到 Google 雲端硬碟，另存成 Google 試算表。分頁名稱不要改。
2. 共用 → 一般存取權改成「知道連結的使用者：檢視者」。（只有彙總數字；若公司不允許公開連結，改用 GitHub Actions 同步成 json，見下方）
3. 複製試算表網址中 `/d/` 和 `/edit` 之間那段 ID，貼到 `index.html` 的 `CONFIG.sheetId`。
4. 把 `index.html` 放進 GitHub repo，Settings → Pages → Deploy from branch `main` / root。

沒填 `sheetId` 時，頁面會用內建快照（2026/11/30 為止的資料）。

## 每週一更新（約 15 分鐘）

| 分頁 | 做什麼 |
|---|---|
| 好友_每日 | LINE 後台匯出好友 CSV，把新的日期往下貼 |
| CRM_每週 | 上週 LINE 導客的建檔、來人、成交（只填數字） |
| 增粉來源_每週 | 六大來源各一列：漸強標籤上週新增人數 |
| 推播_每則 | 上週每則推播一列（推播後 3 天回填） |
| LINE廣告_明細 | 廣告後台廣告層級報表整段貼上；新波次到「LINE廣告_波次」加一列 |
| 名單經營_每月、活動_每檔 | 每月初、活動結案後 |

## 不公開試算表的做法

照「電子報 BI」的模式：GitHub Actions 用服務帳號讀私人試算表，輸出 `data.json` 到 repo；把 `index.html` 的讀取改成 `fetch("data.json")`。
