# DiaryX

**Completely Free · Privacy-First · Your Journal, Your Rules**  
**完全免費 · 隱私優先 · 你的手帳，你作主**  
**完全免费 · 隐私优先 · 你的手帐，你作主**  
**完全無料 · プライバシー最優先 · あなたの手帳、あなたのルール**

[English](#english) | [繁體中文](#繁體中文) | [简体中文](#简体中文) | [日本語](#日本語) | [Testing Guide / 測試指南](./TESTING.md)

---

## App Demo · 介面與自訂效果演示 · 界面与自定义效果演示 · アプリデモ

> Watch **DiaryX** in action — showcasing custom AI-generated pastel backgrounds, custom bottom toolbar icons, and smooth tab transitions across **Journal**, **Library**, **Memory**, **Settings**, and **About**.  
> 實際操作演示 —— 展示自訂 AI 粉彩背景、自訂底部工具列圖示，以及 **Journal**、**Library**、**Memory**、**Settings** 與 **About** 五大分頁的流暢切換效果。  
> 实际操作演示 —— 展示自定义 AI 粉彩背景、自定义底部工具栏图标，以及 **Journal**、**Library**、**Memory**、**Settings** 与 **About** 五大标签页的流畅切换效果。  
> 実際の動作デモ —— カスタム AI パステル背景、カスタム下部ツールバーアイコン、および **Journal**・**Library**・**Memory**・**Settings**・**About** の5つのタブのスムーズな切り替えをご覧ください。

https://github.com/user-attachments/assets/ad401c51-a4a0-44d8-8f19-c0b7c655b891

---

## English

DiaryX is a free-form canvas journaling and scrapbooking app for iOS/iPadOS. Designed with zero bloat, no ads, no accounts, and 100% local sandbox storage, your memories stay completely on your device under your full control.

### Key Features
- **Free-Form Canvas:** Freely move, scale, and rotate text, SF Symbols, and imported images with smooth gesture rendering.
- **Full UI Customization:** Import your own app UI background and custom toolbar icons, and customize text colors infinitely using the native iOS Color Picker.
- **Portrait-Locked Layout:** Strictly locked to portrait orientation to prevent free-form canvas elements from shifting or breaking layout.
- **100% Offline & Private:** No servers, no cloud sync conflicts, no tracking. All journal data stays inside your local sandbox and is accessible via the iOS Files app.
- **Clean Export:** Export your finished journal pages directly as PNG images.

### Installation (Sideloading)
1. Download the latest `.ipa` file from the [Releases](../../releases) page.
2. Verify file integrity using the `SHA-256` checksum provided in the release notes.
3. Install on your device using your preferred sideloading tool (**SideStore is recommended**):
   - **SideStore (Recommended):** Import the `.ipa` and sign with your personal Apple ID for the most stable experience.
   - **LiveContainer (Compatibility Testing Environment):** Import and launch inside the container. Please note that LiveContainer may experience anomalies due to limitations or compatibility issues within the container itself, even after adjusting settings. *(On iPadOS, please also set `UIDeviceFamily` to `1` in LiveContainer's own `Info.plist` to force portrait iPhone simulator mode and prevent UI layout anomalies.)*

> **Disclaimer:** This `.ipa` is provided without pre-bundled signing certificates. Users are responsible for signing the binary with their own Apple ID for personal testing and use.

### Multi-Device Testing & Feedback
Help make **DiaryX** more reliable before wider release! If you are testing on different iPhone/iPad models, real devices vs. simulators, or a dual-screen **iPhone Duo**, please check the **[Testing Guide (TESTING.md)](./TESTING.md)** and report your findings or screenshots on **[GitHub Issues](../../issues)**. Thank you for testing!

### Repository Scope
- **Public:** Releases (`.ipa`), documentation, testing guide, release notes, and preview media.
- **Private:** Swift source code, Xcode project, and original assets.

### License
DiaryX is proprietary, closed-source software. All rights reserved. See [LICENSE](./LICENSE) for full terms.

---

## 繁體中文

DiaryX 是一款專為 iOS / iPadOS 打造的自由畫布手帳與日記 App。秉持零多餘功能、無廣告、免帳號與 100% 本機沙盒儲存的設計理念，讓你的每一段回憶完全留在自己的裝置中，由你全權掌控。

### 核心特色
- **自由畫布排版：** 自由拖曳、縮放與旋轉文字、SF Symbols 與自行匯入的圖片，享受流暢直覺的手勢操作體驗。
- **全介面高度自訂：** 支援自行匯入 App 介面背景與底部工具列圖示，並可透過 iOS 原生調色盤（Color Picker）無限自訂文字顏色。
- **直向版面鎖定：** 嚴格鎖定為直向顯示，徹底避免自由畫布元素因螢幕旋轉而跑版或位移。
- **100% 離線與隱私優先：** 無伺服器、無雲端同步衝突、無任何追蹤。所有日記資料皆存放在本機沙盒內，並可透過 iOS「檔案」App 隨時管理與備份。
- **純淨圖片匯出：** 一鍵將完成的手帳頁面匯出為高畫質 PNG 圖片。

### 安裝方式（側載 Sideloading）
1. 前往 [Releases](../../releases) 頁面下載最新版本的 `.ipa` 檔案。
2. 建議使用發布說明中提供的 `SHA-256` 校驗碼確認檔案完整性。
3. 使用側載工具安裝至裝置（**建議使用 SideStore**）：
   - **SideStore（推薦）：** 匯入 `.ipa` 並使用您個人的 Apple ID 進行簽署安裝，整體相容性與穩定度最佳。
   - **LiveContainer（相容性測試環境）：** 匯入並於容器內啟動。請留意 LiveContainer 屬於容器環境，即使調整設定仍可能因容器本身限制或相容性問題導致本 App 出現異常。*（若在 iPadOS 上測試，請將 **LiveContainer 本身** 的 `UIDeviceFamily` 設為 `1`，以強制開啟直向 iPhone 模擬視窗模式，避免 UI 顯示異常。）*

> **免責聲明：** 本儲存庫提供之 `.ipa` 不包含任何預先綁定的簽署憑證，使用者需自行透過個人 Apple ID 簽署並僅供個人測試與使用。

### 多裝置測試與回饋
歡迎協助在正式廣泛上架前驗證不同裝置的穩定度！如果你正在使用不同型號的 iPhone / iPad、實機或模擬器，或是雙螢幕的 **iPhone Duo** 進行測試，請參閱 **[測試指南（TESTING.md）](./TESTING.md#繁體中文)**，並前往 **[GitHub Issues](../../issues)** 回報畫面狀況或截圖。非常感謝每一位幫忙測試的夥伴！

### 儲存庫公開範圍
- **公開（Public）：** Releases（`.ipa` 安裝包）、說明文件、測試指南、版本更新紀錄與預覽影片／截圖。
- **不公開（Private）：** Swift 原始碼、Xcode 專案檔與原始設計素材。

### 授權條款
DiaryX 為專有閉源軟體，保留所有權利。完整條款請參閱 [LICENSE](./LICENSE)。

---

## 简体中文

DiaryX 是一款专为 iOS / iPadOS 打造的自由画布手帐与日记 App。秉持零多余功能、无广告、免账号与 100% 本地沙盒存储的设计理念，让你的每一段回忆完全留在自己的设备中，由你全权掌控。

### 核心特色
- **自由画布排版：** 自由拖拽、缩放与旋转文字、SF Symbols 与自行导入的图片，享受流畅直观的手势操作体验。
- **全界面高度自定义：** 支持自行导入 App 界面背景与底部工具栏图标，并可通过 iOS 原生取色器（Color Picker）无限自定义文字颜色。
- **竖屏版面锁定：** 严格锁定为竖屏显示，彻底避免自由画布元素因屏幕旋转而跑版或位移。
- **100% 离线与隐私优先：** 无服务器、无云端同步冲突、无任何追踪。所有日记数据皆存放在本地沙盒内，并可通过 iOS“文件” App 随时管理与备份。
- **纯净图片导出：** 一键将完成的手帐页面导出为高清 PNG 图片。

### 安装方式（侧载 Sideloading）
1. 前往 [Releases](../../releases) 页面下载最新版本的 `.ipa` 文件。
2. 建议使用发布说明中提供的 `SHA-256` 校验码确认文件完整性。
3. 使用侧载工具安装至设备（**建议使用 SideStore**）：
   - **SideStore（推荐）：** 导入 `.ipa` 并使用您个人的 Apple ID 进行签署安装，整体体验与稳定性最佳。
   - **LiveContainer（兼容性测试环境）：** 导入并于容器内启动。请注意 LiveContainer 属于容器环境，即便进行相关设置调整，仍可能因容器本身的限制或兼容性问题导致本 App 出现异常。*（若在 iPadOS 上测试，请将 **LiveContainer 本身** 的 `UIDeviceFamily` 设为 `1`，以强制开启竖屏 iPhone 模拟窗口模式，避免 UI 显示异常。）*

> **免责声明：** 本仓库提供之 `.ipa` 不包含任何预先绑定的签署证书，用户需自行通过个人 Apple ID 签署并仅供个人测试与使用。

### 多设备测试与反馈
欢迎协助在正式广泛发布前验证不同设备的稳定性！如果你正在使用不同型号的 iPhone / iPad、真机或模拟器，或是双屏的 **iPhone Duo** 进行测试，请参阅 **[测试指南（TESTING.md）](./TESTING.md#简体中文)**，并前往 **[GitHub Issues](../../issues)** 反馈显示情况或截图。非常感谢每一位帮忙测试的朋友！

### 仓库公开范围
- **公开（Public）：** Releases（`.ipa` 安装包）、说明文档、测试指南、版本更新记录与预览视频／截图。
- **不公开（Private）：** Swift 源码、Xcode 工程文件与原始设计素材。

### 许可协议
DiaryX 为专有闭源软件，保留所有权利。完整条款请参阅 [LICENSE](./LICENSE)。

---

## 日本語

DiaryX は、iOS / iPadOS 向けの自由キャンバス型手帳・日記アプリです。余計な機能や広告、アカウント登録を一切排除し、100% ローカルサンドボックス保存を採用することで、大切な思い出をすべてご自身の端末内だけで安全に管理できます。

### 主な特徴
- **自由なキャンバスレイアウト：** テキスト、SF Symbols、読み込んだ画像を直感的なジェスチャーで自由に移動・拡大縮小・回転できます。
- **UI のフルカスタマイズ：** アプリの背景画像や下部ツールバーのアイコンを自由にインポートでき、テキストカラーも iOS 標準のカラーピッカーで無限にカスタマイズ可能です。
- **縦画面（ポートレート）固定：** 画面回転によるレイアウト崩れを防ぐため、縦画面表示に完全固定されています。
- **100% オフライン＆プライバシー最優先：** サーバー通信、クラウド同期の競合、トラッキングは一切ありません。すべてのデータは端末のローカルサンドボックスに保存され、iOS の「ファイル」アプリからいつでもアクセス・バックアップできます。
- **クリーンな画像書き出し：** 作成した手帳ページをワンタップで PNG 画像として書き出せます。

### インストール方法（サイドロード）
1. [Releases](../../releases) ページから最新版の `.ipa` ファイルをダウンロードします。
2. リリースノートに記載された `SHA-256` チェックサムでファイルの整合性を確認してください。
3. サイドロードツールを使用して端末にインストールします（**SideStore の利用を推奨します**）：
   - **SideStore（推奨）：** `.ipa` をインポートし、ご自身の Apple ID で署名してインストールします。最も安定した動作が期待できます。
   - **LiveContainer（互換性テスト環境）：** コンテナ内にインポートして起動します。LiveContainer はコンテナ環境のため、設定を変更してもコンテナ自体の制限や互換性の問題により、本アプリの動作に異常が生じる場合があります。*（iPadOS でテストする場合は、UI の表示崩れを防ぐため、**LiveContainer 本体** の `UIDeviceFamily` を `1` に設定し、縦向きの iPhone シミュレーターモードで強制起動させてください。）*

> **免責事項：** 本リポジトリで配布される `.ipa` には署名証明書は含まれていません。個人でのテストおよび使用を目的として、ユーザーご自身の Apple ID で署名を行ってください。

### マルチデバイステスト＆フィードバック
より多くの環境で安定して動作するよう、実機テストへのご協力をお待ちしております！各種 iPhone / iPad、実機またはシミュレーター、あるいはデュアルスクリーンの **iPhone Duo** でテストされている方は、**[テストガイド（TESTING.md）](./TESTING.md#日本語)** をご確認のうえ、**[GitHub Issues](../../issues)** まで動作状況やスクリーンショットをお寄せください。テストにご協力いただいた皆さまに心より感謝いたします！

### リポジトリの公開範囲
- **公開（Public）：** Releases（`.ipa` ファイル）、ドキュメント、テストガイド、リリースノート、プレビュー動画・スクリーンショット。
- **非公開（Private）：** Swift ソースコード、Xcode プロジェクトファイル、オリジナルアセット。

### ライセンス
DiaryX はプロプライエタリなクローズドソースソフトウェアです。無断複写・転載を禁じます。詳細は [LICENSE](./LICENSE) をご覧ください。
