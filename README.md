# Quick Note App

一款簡潔高效的跨平台筆記應用，支持手機端、桌面端和 Web 端同步。

## 功能特性

- 📝 快速記錄筆記
- 📱 手機端（iOS + Android）
- 💻 桌面端（macOS + Windows）
- 🌐 Web 端
- ☁️ 雲端同步

## 技術棧

- **移動端**: React Native
- **桌面端**: Electron
- **Web**: Next.js
- **後端**: FastAPI

## 項目結構

```
quick-note-app/
├── apps/
│   ├── mobile/          # React Native
│   ├── desktop/         # Electron
│   └── web/             # Next.js
├── backend/             # FastAPI
├── packages/
│   ├── ui/              # 共享 UI 組件
│   └── api/             # 共享 API 定義
└── README.md
```
