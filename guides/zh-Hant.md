<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <b>繁體中文</b> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a> &nbsp;·&nbsp; <a href="../guides/ru.md">Русский</a></p>

<img width="100%" src="../media/zh-Hant/cover.png" alt="PanelPeak · Mac 多螢幕管理工具">

<p align="center"><a href="https://panelpeak.pages.dev/zh-tw/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ 下載通用版 ZIP</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/zh-tw/download/">安裝說明</a> &nbsp;·&nbsp; <a href="#license">購買與啟用</a></p>

# PanelPeak · Mac 多螢幕管理工具

在選單列分別調整內建與外接螢幕的亮度、字級與更新率。切換模式後試用 15 秒，未確認就自動復原。

**公開測試版 0.9.1 (91)** · macOS 13.0+ · Apple 晶片及 Intel · 八種語言

**免費試用 7 天 · 人民幣 29 元買斷 · 每台 Mac 一次付費**

> 本機簽署，尚未公證。初次開啟前請參閱安裝說明。 [Apple 安全說明](https://support.apple.com/zh-tw/102445)
>
> 通用套件適用於 macOS 13 以上。已在 Apple 晶片 Mac 驗證虛擬螢幕切換模式與還原。Intel 僅驗證建置。實體螢幕背光、DDC/CI、HDR 與轉接器相容性仍待實機測試。

## 0.9.1 · 安全啟動後可直接恢復正常模式

修正正常結束後再次開啟卻進入「安全啟動」的問題。異常結束後仍會暫停自動化與硬體控制。

從舊版升級後，若仍看到提示，請在選單列開啟「快調」，按一下「恢復正常模式」。控制台頂端也有此按鈕。無須重新啟動，目前的虛擬螢幕和解析度維持不變，手動暫停的規則也會保持暫停。

> 遠端使用 Mac mini 時，結束舊版會關閉它建立的虛擬螢幕。請先確認有備用連線或能直接操作該 Mac，再結束並覆蓋安裝。

## 看看實際介面

以下為原生 App 截圖，螢幕和讀數使用範例資料。

<p align="center"><img width="45%" src="../media/zh-Hant/home.png" alt="快調"> &nbsp; <img width="45%" src="../media/zh-Hant/dark.png" alt="快調 ◐"></p>

**快調** · 按住選單列圖示向下拖移，指向亮度列預覽，放開套用。點數字可精確輸入。

**字級尺** · 先比較同一行字，再選字更大或空間更多。將兩個模式加入喜好項目，即可來回切換。

<img width="100%" src="../media/zh-Hant/modes.gif" alt="快調 · 字級尺 · 保留這次調整？">

### 排列與鏡像

拖移螢幕對齊邊緣，先看游標能在哪裡跨越。排列與鏡像輸出皆可限時試用。

<img width="100%" src="../media/zh-Hant/layout.png" alt="排列與鏡像">

### 工作區與規則

分別記住房間與公司的常用設定。重新接上時，先核對螢幕及即將變更的項目。

<img width="100%" src="../media/zh-Hant/desks.png" alt="工作區與規則">

### 虛擬螢幕

為簡報或分享建立獨立桌面。符合條件的外接副螢幕也能試用虛擬 HiDPI 鏡像輸出。

<img width="100%" src="../media/zh-Hant/virtual.png" alt="虛擬螢幕">

## 使用指南

[調整外接螢幕亮度](https://panelpeak.pages.dev/zh-tw/guides/brightness/) · [放大字級，保持清晰](https://panelpeak.pages.dev/zh-tw/guides/hidpi/) · [建立虛擬桌面](https://panelpeak.pages.dev/zh-tw/guides/virtual/) · [切錯模式如何還原](https://panelpeak.pages.dev/zh-tw/guides/recovery/)

**切錯模式如何還原** · 試用顯示模式時，按 Esc 或點「復原」。若看不到畫面，請先保持纜線連接，等待 15 秒倒數結束。 若仍看得到選單列，請右鍵點圖示，選「找回螢幕」。在「診斷與復原」核對辨識結果與還原紀錄，確認目標再操作。 按住 Shift 啟動 App 可暫停自動化和硬體通道。倒數只保護指定顯示設定，無法復原斷電、切換輸入來源或拔線。必要時請用螢幕實體按鍵。 確認畫面正常後，在「快調」中按一下「恢復正常模式」。若無法讀取設定，請先還原備份或匯入有效的設定。

## 下載與安裝 PanelPeak

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [版本說明](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

將 ZIP 和校驗檔放在同一資料夾。從該資料夾開啟終端機，執行下方指令。檔名旁應顯示 OK。若失敗，請停止安裝。

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. 先核對下載來源和 SHA-256。更新前請匯出設定，結束舊版並保留舊版備份。
2. 解壓縮 ZIP，將 PanelPeak 拖到「應用程式」。本版沒有 Developer ID 簽章與 Apple 公證，macOS 可能阻止開啟。請先閱讀 Apple 的安全說明，無法確認來源時請勿執行。 [Apple 安全說明](https://support.apple.com/zh-tw/102445)
3. 在選單列點小螢幕圖示。先核對螢幕及可用模式，再決定是否開始試用。

依需求授權。子母畫面與轉送可能需要螢幕錄製權限，部分按鍵功能需輔助使用權限。軟體音訊處理需要 macOS 14.2 和相容輸出，控制中心延伸功能需 macOS 26。

實體螢幕可用模式取決於系統與連線。虛擬 HiDPI 可為部分副螢幕增加選項。目前版本不會覆寫系統 EDID、寫入螢幕韌體、強制 RGB 或 VRR，也不提供超過系統限制的 XDR 增亮。

<a id="license"></a>

## 購買與啟用

**人民幣 29 元買斷 · 每台 Mac 一次付費**

在「購買與啟用」點「免費試用 7 天」才開始計時，連續 168 小時。無自動續訂。

1. 請先用自己的螢幕、線材與擴充基座試用。確定適合後點「撰寫購買郵件」，核對裝置碼再寄出。
2. 等候郵件回覆付款方式。人工確認收款後，啟用碼會寄回原信箱。已付款請勿重複支付。
3. 在 App 中貼上完整啟用碼，點「啟用」。驗證在本機離線完成。請保留購買郵件與訂單編號。

試用結束後保留設定，仍可還原螢幕與停止工作。同機遺失啟用碼或更換 Mac，請從「找回或換機」聯絡，提供原訂單編號。換機需先停用舊機，再由人工補發。

## 隱私權說明

螢幕設定、工作區、試用與啟用紀錄存於這台 Mac。裝置碼是 PanelPeak 專用的裝置摘要，購買郵件範本不含原始序號。

只有你寄出郵件，賣家才會收到寄件地址和內容。訂單與裝置綁定紀錄用於確認付款、補發與換機。資料或訂單問題請在原郵件中提出。

[隱私權說明](https://panelpeak.pages.dev/zh-tw/privacy/)

## 回報問題

GitHub 回報公開可見。請移除信箱、裝置碼、訂單、啟用碼和未去識別的記錄及截圖。

[回報問題](https://github.com/yh3434/PanelPeak/issues/new/choose)
