<div align="center">

<img src="app/assets/images/logo.png" width="96" alt="CampusLife" />

# CampusLife

**班表與記帳的跨平台 App（Flutter 版易記帳）**

![Flutter](https://img.shields.io/badge/Flutter-3-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3-0175C2?style=flat-square&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-hooks-00B4AB?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-NAS-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Codemagic](https://img.shields.io/badge/Codemagic-iOS_CI-F45E3F?style=flat-square&logo=codemagic&logoColor=white)

</div>

---

## 📖 簡介

CampusLife 是一個看班表、記帳的手機 App，可以編譯成 Android、iOS、Web 與 Windows。最大的特色是**拍照匯入班表**：用 ML Kit 辨識班表照片，自動找出自己和同事的班；另外也有記帳、信用卡、電子發票與好友班表等功能。後端是 FastAPI，資料庫放在 NAS 上的 MySQL。

## ✨ 功能特色

- 🗓️ **班表**：月曆檢視、新增 / 編輯班次、查看今天誰上班、好友班表
- 📸 **班表照片匯入**：ML Kit 文字辨識，處理透視變形、自動對應員工名稱與班別
- 💼 **工作與薪資**：多份工作、收入統計
- 💰 **記帳**：新增 / 編輯交易、信用卡與銀行帳戶
- 🧾 **電子發票**、🏦 **銀行通知**自動記帳
- 🔐 **帳號**：Email 註冊登入、忘記密碼、Google 登入
- 🔔 **本機通知**：上班提醒

## 🏗️ 系統架構

```mermaid
flowchart LR
    subgraph Devices["裝置"]
        Android["Android"]
        iOS["iOS"]
        Web["Web / Windows"]
    end

    App["Flutter App<br/>Riverpod + go_router"]
    MLKit["ML Kit<br/>文字辨識（裝置端）"]
    API["FastAPI<br/>NAS :3001"]
    DB[("MySQL<br/>NAS")]

    Android & iOS & Web --> App
    App --> MLKit
    App -- "HTTPS / JWT" --> API
    API -- "SQLAlchemy" --> DB
```

## 🧰 技術棧

| 層 | 技術 |
| --- | --- |
| App | Flutter 3、Dart 3、hooks_riverpod、flutter_hooks、go_router |
| UI 元件 | table_calendar、intl、image_picker、file_picker |
| 裝置功能 | google_mlkit_text_recognition、flutter_local_notifications、google_sign_in |
| 後端 | FastAPI、SQLAlchemy、PyMySQL、python-jose（JWT）、passlib / bcrypt、LINE Bot SDK |
| 資料庫 | MySQL（NAS） |
| CI / 發佈 | Codemagic（iOS 雲端建置）、Sideloadly 安裝 |

## 📂 專案結構

```text
apps/
├── app/                  # Flutter 前端
│   └── lib/
│       ├── features/       # 自動記帳、銀行通知、電子發票、班表匯入、設定
│       ├── screens/        # 首頁、班表、記帳、好友、登入…
│       ├── providers/      # Riverpod 狀態
│       ├── services/       # API client
│       ├── models/ widgets/ data/
│       └── router.dart
├── api/                  # FastAPI 後端
│   ├── main.py
│   ├── models.py / schemas.py
│   ├── routers/            # auth、cards、einvoice、bank_notify…
│   └── migrate_*.py        # 手動 schema 變更腳本
├── scripts/              # start-dev / stop-dev（SSH tunnel + API）
├── codemagic.yaml        # iOS 建置設定
└── RUNBOOK.md            # 開發與部署手冊
```

## 🚀 快速開始

```powershell
# 1. 開 SSH tunnel 到 NAS 的 MySQL 並啟動 API（http://127.0.0.1:8000/docs）
.\scripts\start-dev.ps1

# 2. 啟動 Flutter
cd app
flutter run -d chrome     # 或接 Android / iOS 裝置

# 3. 結束時關閉 tunnel 與 API
.\scripts\stop-dev.ps1
```

> ⚠️ `app/lib/services/api_client.dart` 的 `baseUrl` 預設指向正式環境；要測本機後端時暫時改成 `http://127.0.0.1:8000`，記得別 commit。

### 手動建置

```powershell
cd app
flutter build apk --release   # Android
flutter build web --release   # Web
```

## 🚢 部署

| 平台 | 方式 |
| --- | --- |
| iOS | push 到 `master` 自動觸發 Codemagic，下載 `unsigned.ipa` 用 Sideloadly + 免費 Apple ID 簽名安裝（7 天重簽一次） |
| 後端 | `scp` 檔案到 NAS 的 `~/yiwallet`，再 `systemctl restart yiwallet` |
| 資料庫 | 沒有 migration 工具，改 `models.py` 新增欄位時要手動 `ALTER TABLE`（參考 `migrate_*.py`） |

完整步驟見 [`RUNBOOK.md`](RUNBOOK.md)。
