# DiaryX Testing Guide · 測試指南 · 测试指南 · テストガイド

[English](#english) | [繁體中文](#繁體中文) | [简体中文](#简体中文) | [日本語](#日本語)

---

## English

Thank you for helping test **DiaryX** across different devices, screen sizes, and environments! Because testing on every physical device and dual-screen setup is difficult solo, community feedback is hugely helpful before broader release.

### Multi-Device & iPhone Duo Testing Checklist

If you are testing on different iPhone/iPad models, real devices vs. simulators, or a dual-screen **iPhone Duo**, please help verify:

1. **Device & Environment:**
   - Device model (e.g., iPhone, iPad, or **iPhone Duo**) and iOS/iPadOS version.
   - Real device or simulator, and sideloading/installation method (e.g., SideStore or LiveContainer).
2. **Portrait Layout & Bounds:**
   - Does the layout stay properly proportioned in portrait mode?
   - Do cards, toolbars, or `FullScreenCover` modals clip, overflow, or freeze?
3. **iPhone Duo (Dual-Screen) Behavior:**
   - What happens when switching between the inner and outer screens on an **iPhone Duo**, folding/unfolding, or resizing windows?
   - Do custom backgrounds, aspect ratios, or modals shift or clip during screen transitions?
4. **Steps & Screenshots:**
   - Please share steps to reproduce any visual glitches, layout shifts, or crashes, along with screenshots or screen recordings if possible.

### Thank You to Our Testers
Huge thanks to everyone testing **DiaryX**, reporting bugs, and sharing feedback on different devices and **iPhone Duo** setups. Your time and notes help make the app much more stable for everyone.

---

## 繁體中文

感謝你協助在各種裝置、螢幕尺寸與環境下測試 **DiaryX**！由於單人難以取得所有實體機型與雙螢幕裝置進行完整驗證，來自社群的實機測試與回報對提升穩定度非常有幫助。

### 多裝置與 iPhone Duo 測試檢查清單

如果你正在使用不同型號的 iPhone / iPad、實機或模擬器，或是雙螢幕的 **iPhone Duo** 進行測試，歡迎協助確認以下項目：

1. **裝置與環境資訊：**
   - 裝置型號（例如各款 iPhone、iPad，或 **iPhone Duo**）與 iOS / iPadOS 版本。
   - 實機或模擬器，以及安裝／側載方式（例如 SideStore 或 LiveContainer）。
2. **直向版面與邊界表現：**
   - 在直向模式下，整體版面比例是否維持正常？
   - 卡片、工具列或 `FullScreenCover` 彈窗是否有裁切、超出邊界或卡住的情況？
3. **iPhone Duo（雙螢幕）行為：**
   - 在 **iPhone Duo** 上切換內外螢幕、折疊／展開或調整視窗大小時，畫面是否正常？
   - 螢幕切換過程中，自訂背景、比例或彈窗是否會跑版、偏移或被裁切？
4. **重現步驟與截圖：**
   - 若遇到畫面異常、跑版或閃退，請提供簡短的重現步驟，並附上截圖或螢幕錄影會更有幫助。

### 感謝幫忙測試的人
衷心感謝每一位協助測試 **DiaryX**、回報問題並提供建議的夥伴，特別是幫忙驗證不同裝置與 **iPhone Duo** 表現的測試者。你的每一次回報都讓這個 App 更穩固。

---

## 简体中文

感谢你协助在各种设备、屏幕尺寸与环境下测试 **DiaryX**！由于单人难以覆盖所有实体机型与双屏设备进行完整验证，来自社区的实机测试与反馈对提升稳定性非常有帮助。

### 多设备与 iPhone Duo 测试检查清单

如果你正在使用不同型号的 iPhone / iPad、真机或模拟器，或是双屏的 **iPhone Duo** 进行测试，欢迎协助确认以下项目：

1. **设备与环境信息：**
   - 设备型号（例如各款 iPhone、iPad，或 **iPhone Duo**）与 iOS / iPadOS 版本。
   - 真机或模拟器，以及安装／侧载方式（例如 SideStore 或 LiveContainer）。
2. **竖屏版面与边界表现：**
   - 在竖屏模式下，整体版面比例是否保持正常？
   - 卡片、工具栏或 `FullScreenCover` 弹窗是否有裁剪、超出边界或卡死的情况？
3. **iPhone Duo（双屏）行为：**
   - 在 **iPhone Duo** 上切换内外屏幕、折叠／展开或调整窗口大小时，画面是否正常？
   - 屏幕切换过程中，自定义背景、比例或弹窗是否会出现错位、偏移或被裁剪？
4. **复现步骤与截图：**
   - 如遇到显示异常、错位或闪退，请提供简要的复现步骤，附上截图或录屏会更有帮助。

### 感谢帮忙测试的人
衷心感谢每一位协助测试 **DiaryX**、反馈问题并提供建议的朋友，特别是帮忙验证不同设备与 **iPhone Duo** 表现的测试者。你的每一次反馈都让这款应用更加完善。

---

## 日本語

さまざまな端末・画面サイズ・環境で **DiaryX** のテストにご協力いただきありがとうございます！個人ですべての実機やデュアルスクリーン端末を網羅して検証するのは難しいため、コミュニティからの実機テストやフィードバックがとても役立ちます。

### マルチデバイス＆ iPhone Duo テストチェックリスト

各種 iPhone / iPad、実機またはシミュレーター、あるいはデュアルスクリーンの **iPhone Duo** でテストされている方は、以下の点をご確認ください：

1. **端末と環境：**
   - 端末モデル（各種 iPhone、iPad、または **iPhone Duo**）と iOS / iPadOS のバージョン。
   - 実機かシミュレーターか、およびインストール／サイドロード方法（SideStore や LiveContainer など）。
2. **縦画面レイアウトと表示領域：**
   - 縦画面表示でレイアウトの比率は適切に保たれていますか？
   - カードやツールバー、`FullScreenCover` モーダルに見切れ・はみ出し・フリーズはありませんか？
3. **iPhone Duo（デュアルスクリーン）の動作：**
   - **iPhone Duo** で内外画面の切り替え、開閉、ウィンドウサイズ変更を行った際、表示は正常ですか？
   - 画面切り替え時に、カスタム背景や比率、モーダルがズレたり切れたりしませんか？
4. **再現手順とスクリーンショット：**
   - 表示崩れやレイアウトのズレ、クラッシュが発生した場合は、簡単な再現手順とあわせてスクリーンショットや画面録画をご共有ください。

### テストにご協力いただいた皆さまへ
**DiaryX** のテスト、不具合報告、フィードバックにご協力いただいたすべての方に心より感謝申し上げます。特にさまざまな端末や **iPhone Duo** での検証にご協力いただいた皆さまのおかげで、より安定したアプリへと近づいています。
