# 謎之茶室 mizusalon

為 HarmonyOS NEXT 原生打造的第三方 Telegram 客戶端。
A native third-party Telegram client for HarmonyOS NEXT.

> 本應用非 Telegram 官方應用，與 Telegram 無隸屬關係，亦未獲其背書。
> This app is not an official Telegram app and is not affiliated with or endorsed by Telegram.

## 下載 / Download

**鴻蒙版**：[華為應用市場（AppGallery）](https://appgallery.huawei.com/app/detail?id=net.mshwinfo.mizusalon&channelId=SHARE&source=appshare)，或在應用市場搜尋「謎之茶室」或「mizusalon」。
**HarmonyOS**: [HUAWEI AppGallery](https://appgallery.huawei.com/app/detail?id=net.mshwinfo.mizusalon&channelId=SHARE&source=appshare), or search for "mizusalon" there.

**Android / Windows 測試版**（Android 8.0 以上、Windows 10 / 11 x64；功能與鴻蒙版大致相同，差異見下載頁）：
https://mshwinfo.github.io/mizusalon-privacy/downloads/
**Android / Windows test builds** (Android 8.0+, Windows 10 / 11 x64; mostly the same features as the HarmonyOS app, differences are listed on the page): see the download page above.

## 簡介

謎之茶室使用 Telegram 官方開放的 TDLib 函式庫與公開 API 連線到 Telegram 服務，介面以 ArkUI 原生打造，不是網頁包裝。

- **原生體驗**：支援系統手勢與深色模式；介面語言繁體中文、简体中文、English、日本語、한국어、Tiếng Việt、Русский、Español。
- **登入與帳號**：手機號碼、兩步驗證、QR 碼登入；最多 5 個帳號，可隨時切換；本機密碼鎖。
- **對話與訊息**：資料夾、群組、頻道、論壇主題、留言串；照片、影片、語音、檔案、貼圖、投票、位置；回覆、轉發、編輯、表情回應、排程與靜音傳送。
- **通話**：1 對 1 語音 / 視訊通話、多人通話、群組語音聊天室。
- **秘密對話**：端對端加密，只存在雙方裝置。
- **機器人與小程式**、**限時動態**、**群組管理**、**訊息翻譯**、中英文之間自動加空格。
- **隱私**：聊天內容只在您的裝置與 Telegram 伺服器之間傳輸（自己打開離線通知時，通知會短暫經過轉送伺服器，不保存），開發者不收集任何個人資料；本應用自己不放廣告、不含追蹤元件（頻道裡可能有 Telegram 官方的贊助訊息）。詳見[隱私權政策](PRIVACY_POLICY.md)。
- **離線通知**：2.0.0 起可以在「設定 → 通知」打開（預設關閉），App 關閉時好友與群組的新訊息會提醒「你有新訊息」。

## Overview

mizusalon connects to Telegram through Telegram's official open-source TDLib library and public API, with a native ArkUI interface rather than a web wrapper.

- **Native experience**: system gestures and dark mode; UI in Traditional Chinese, Simplified Chinese, English, Japanese, Korean, Vietnamese, Russian and Spanish.
- **Sign-in and accounts**: phone number, two-step verification, QR sign-in; up to 5 accounts; local passcode lock.
- **Chats and messages**: folders, groups, channels, forum topics, comments; photos, videos, voice, files, stickers, polls, locations; reply, forward, edit, reactions, scheduled and silent sending.
- **Calls**: one-to-one voice and video calls, group calls, group voice chats.
- **Secret chats**: end-to-end encrypted, stored only on the two devices.
- **Bots and Mini Apps**, **stories**, **group management**, **message translation**, automatic spacing between CJK and Latin text.
- **Privacy**: your chats travel only between your device and Telegram's servers (if you turn on offline notifications, they pass briefly through a relay that keeps nothing); the developer collects no personal data; the app adds no ads of its own and no trackers (channels may show Telegram's official sponsored messages). See the [Privacy Policy](PRIVACY_POLICY.md).
- **Offline notifications**: from 2.0.0 you can turn them on in Settings → Notifications (off by default); new messages from friends and groups then show a "You have new messages" alert while the app is closed.

## 版本紀錄 / Release notes

### 1.1.0（2026-12-07）

- 聊天：@ 提及一鍵跳轉、跳到指定日期、查看已讀時間與看過的人、轉發可加留言
- 貼圖推薦、熱門貼圖、傳送骰子等動畫表情
- 下載清單；從通訊錄尋找朋友（用系統選擇畫面，只送出你勾選的人）
- 頭像歷史、限時動態封存與精選、相似頻道
- 自訂通知音效、本機置頂、各帳號未讀數
- 帳號：生日、隱藏已讀時間、刪除帳號、網路用量
- 群組：排定語音聊天室、錄製、轉讓擁有權

- Jump to @mentions or a date; read times and viewers; forward with a comment
- Sticker suggestions, trending stickers, dice
- Downloads list; find friends from contacts (only the people you pick)
- Profile photo history, story archive and highlights, similar channels
- Custom notification sounds, local pins, unread count per account
- Birthday, hide read time, delete account, network usage
- Scheduled voice chats, recording, ownership transfer

### 1.0.0（2026-12-02）

首次發布。 / Initial release.

## 聯絡 / Contact

- 官網 / Website：https://mizusoft.mshw.info/
- Telegram 群組 / Telegram group（謎之軟件工作室）：https://t.me/+LGXlbVqNJHRjZjY1
- 信箱 / Email：mizuhara@mshw.info

問題回報與建議歡迎到 Telegram 群組，或在本倉庫開 Issue。
Bug reports and suggestions are welcome in the Telegram group or in this repository's Issues.

## 開源元件 / Open-source components

本應用使用 Telegram 官方開源的 [TDLib](https://github.com/tdlib/td)（Boost Software License 1.0）連線到 Telegram 服務；
語音與視訊通話使用 [tgcalls](https://github.com/TelegramMessenger/tgcalls)（GNU LGPL 3.0）與 [tg_owt](https://github.com/desktop-app/tg_owt)（BSD 3-Clause）。
完整清單見 App 內「設定 → 關於」。

The app connects to Telegram through Telegram's official open-source [TDLib](https://github.com/tdlib/td) (Boost Software License 1.0).
Voice and video calls use [tgcalls](https://github.com/TelegramMessenger/tgcalls) (GNU LGPL 3.0) and [tg_owt](https://github.com/desktop-app/tg_owt) (BSD 3-Clause).
The full list is in the app under Settings → About.
