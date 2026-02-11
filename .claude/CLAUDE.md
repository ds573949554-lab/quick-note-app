# Quick Note App - 開發指南

## 項目概述
跨平台筆記應用，支持 iOS、Android、macOS、Windows 和 Web。

## 技術棧
- 移動端: React Native
- 桌面端: Electron
- Web: Next.js
- 後端: FastAPI

## 快速開始

```bash
# 安裝依賴
npm install

# 啟動開發服務
npm run dev:web      # Web 端
npm run dev:mobile   # 移動端
npm run dev:desktop  # 桌面端
```

## 目錄結構
```
├── apps/
│   ├── mobile/     # React Native
│   ├── desktop/    # Electron
│   └── web/        # Next.js
├── backend/        # FastAPI
└── packages/       # 共享代碼
```
