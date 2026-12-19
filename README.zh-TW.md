# bash

> 🌐 [English](README.md) | 繁體中文

2017 年的小型 shell 工具。主要檔案 `tablet.sh` 在 X11 上用 `xsetwacom` 設定 Wacom Intuos 繪圖板的快捷鍵（按鈕 1／3／8／9），對應縮放快捷鍵與 Ctrl／Shift。

## 使用方式

```bash
bash tablet.sh
```

腳本中的裝置名稱寫死為「Wacom Intuos PT S 2」的兩種版本。先用下列指令列出你的裝置：

```bash
xsetwacom list devices
```

再調整裝置名稱，或移除你沒有的硬體。`xsetwacom` 只支援 X11（不支援 Wayland）；使用者需要有存取輸入裝置的權限（通常是加入 `input` 群組）。

## 測試／驗證

沒有自動化測試。請在 X11 桌面手動驗證：

1. 執行 `xsetwacom list devices`，確認名稱相符。
2. 執行 `bash tablet.sh`，在應用程式（例如瀏覽器）按各設定的繪圖板按鈕，確認快捷鍵。
3. 若繪圖板未被偵測，重新插拔或重新開機；可考慮把腳本加入 session 啟動。
4. 還原方式：以 `xsetwacom set ... Button <n> "button <n>"` 重新對應。

## 授權

GPL-3.0 — 見 `LICENSE`。
