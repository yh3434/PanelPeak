<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <b>日本語</b> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a> &nbsp;·&nbsp; <a href="../guides/ru.md">Русский</a></p>

<img width="100%" src="../media/ja/cover.png" alt="PanelPeak · Mac のディスプレイ管理">

<p align="center"><a href="https://panelpeak.pages.dev/ja/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ ユニバーサル ZIP を入手</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/ja/download/">インストール方法</a> &nbsp;·&nbsp; <a href="#license">購入と認証</a></p>

# PanelPeak · Mac のディスプレイ管理

メニューバーから内蔵画面と外部ディスプレイの明るさ、文字サイズ、リフレッシュレートを調整。モード切替は 15 秒以内に確定しなければ元に戻ります。

**公開ベータ版 0.9.1 (91)** · macOS 13.0+ · Apple シリコンと Intel · 8 言語

**7 日間無料 · 29 人民元の買い切り · Mac 1 台ごとの買い切り**

> 一時署名済み、未公証です。初回起動前にインストール方法をご確認ください。 [Apple のセキュリティ情報](https://support.apple.com/ja-jp/102445)
>
> ユニバーサル版は macOS 13 以降が対象です。Apple シリコン搭載 Mac で仮想画面の変更と復元を確認しました。Intel はビルドのみ確認済みです。実機のバックライト、DDC/CI、HDR とアダプタの互換性は未検証です。

## 0.9.1 · 再起動せずに通常モードに戻れます

正常に終了した後、次回の起動時に「セーフモード」になることがある問題を修正しました。異常終了後は引き続き自動化とハードウェア制御を一時停止します。

アップデート後も警告が表示される場合は、メニューバーの「クイック調整」を開き、「通常モードに戻す」をクリックしてください。メインウインドウの上部からも操作できます。仮想ディスプレイと解像度はそのまま維持され、手動で停止したルールも再開されません。

> Mac mini をリモートでお使いの場合、旧版を終了すると作成した仮想ディスプレイも閉じます。別の接続手段か本体を直接操作する方法を確保してから、旧版を終了してアプリを置き換えてください。

## 実際の画面を見る

Mac アプリの画面です。ディスプレイと数値はサンプルです。

<p align="center"><img width="45%" src="../media/ja/home.png" alt="クイック調整"> &nbsp; <img width="45%" src="../media/ja/dark.png" alt="クイック調整 ◐"></p>

**クイック調整** · メニューバーのアイコンから下へドラッグして明るさを確認。放すと反映され、数値を押せば直接入力できます。

**文字サイズ定規** · 同じ文章を見比べて文字の大きさと作業領域を選べます。よく使う 2 つのモードを登録して切り替えられます。

<img width="100%" src="../media/ja/modes.gif" alt="クイック調整 · 文字サイズ定規 · 変更を保持しますか？">

### 配置とミラーリング

画面をドラッグして、ポインタが渡れる場所を確認。配置やミラーリングを確定前に試せます。

<img width="100%" src="../media/ja/layout.png" alt="配置とミラーリング">

### 環境とルール

自宅と職場の設定を別々に保存。再接続したときは対象の画面と変更内容を確認できます。

<img width="100%" src="../media/ja/desks.png" alt="環境とルール">

### 仮想画面

プレゼンや共有用に独立したデスクトップを作成。対応する外付けのサブ画面で仮想 HiDPI のミラーリングも試せます。

<img width="100%" src="../media/ja/virtual.png" alt="仮想画面">

## 使い方

[外付け画面の明るさを調整](https://panelpeak.pages.dev/ja/guides/brightness/) · [文字を大きく鮮明にする](https://panelpeak.pages.dev/ja/guides/hidpi/) · [仮想画面を作成](https://panelpeak.pages.dev/ja/guides/virtual/) · [モード変更後に復元する](https://panelpeak.pages.dev/ja/guides/recovery/)

**モード変更後に復元する** · モード試用中は Esc または「元に戻す」で戻ります。映像が消えたらケーブルを抜かずに 15 秒の終了を待ちます。 メニューバーが見える場合はアイコンを右クリックして「画面を復旧」。復元する前に「診断と復元」で画面の識別と復元履歴を確認します。 Shift を押して起動すると自動化とハードウェア制御を一時停止します。タイマーが保護するのは対象の表示設定だけです。電源、入力切替や配線は本体で確認してください。 表示が正常であることを確認し、「クイック調整」の「通常モードに戻す」をクリックします。設定を読み込めない場合は、先にバックアップを復元するか、有効な設定ファイルを読み込んでください。

## PanelPeak のダウンロードとインストール

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [リリースノート](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

ZIP とチェックサムを同じフォルダに保存。そこでターミナルを開いて次のコマンドを実行し、ファイル名の横の OK を確認します。失敗したらインストールを中止してください。

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. 配布元と SHA-256 を確認。更新前に設定を書き出し、旧版を終了してコピーを保存します。
2. ZIP を展開して PanelPeak をアプリケーションに移動します。Developer ID 署名と Apple の公証がないため macOS が起動を制限する場合があります。Apple の案内を読み、出所を確認できなければ実行しないでください。 [Apple のセキュリティ情報](https://support.apple.com/ja-jp/102445)
3. メニューバーの画面アイコンを押し、試用を始める前に画面と利用可能なモードを確認します。

必要な機能だけ許可してください。ピクチャインピクチャと転送には画面収録、一部のキー操作にはアクセシビリティが必要な場合があります。音声処理には macOS 14.2 と対応出力、コントロールセンター拡張には macOS 26 が必要です。

実際の表示モードは macOS と接続環境で決まります。一部のサブ画面では仮想 HiDPI が使えます。EDID 上書き、ファームウェア書き込み、RGB・VRR の強制、システム上限を超える XDR 増光には対応していません。

<a id="license"></a>

## 購入と認証

**29 人民元の買い切り · Mac 1 台ごとの買い切り**

「購入と認証」で「7 日間無料で試す」を押した時点から 168 時間。自動更新はありません。

1. お手元のモニター、ケーブル、ドックでお試しください。購入する場合は「購入メールを作成」を選び、デバイスコードを確認して送信します。
2. 支払い方法の返信をお待ちください。入金を手作業で確認後、元のアドレスにコードをお送りします。二重払いにご注意ください。
3. アプリにコード全体を貼り付けて「認証」を押します。認証は Mac 上でオフラインで行われます。購入メールと注文番号は保管してください。

試用終了後も設定は残り、画面の復元とタスクの停止ができます。コード紛失や機種変更時は「再発行・移行」から注文番号をお知らせください。移行は旧 Mac の利用を終了してから手動で再発行します。

## プライバシー

画面設定、作業環境、試用と認証の記録は Mac に保存されます。デバイスコードは本製品専用の要約値です。購入メールの雛形に元のシリアル番号は含まれません。

メールを送信すると販売者に送信元と本文が届きます。注文と端末の記録は入金確認、再発行、移行に使います。データや注文に関するお問い合わせは元のメールに返信してください。

[プライバシー](https://panelpeak.pages.dev/ja/privacy/)

## 問題を報告

GitHub の報告は公開されます。メールアドレス、デバイスコード、注文や認証情報、未加工のログや画面は掲載しないでください。

[問題を報告](https://github.com/yh3434/PanelPeak/issues/new/choose)
