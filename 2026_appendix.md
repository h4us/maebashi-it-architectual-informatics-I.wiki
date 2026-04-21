# Blenderの細かいTipsやトラブルシューティング

## 本講義内での推奨設定

Blenderでは、画面のレイアウトや表示内容、多数のショートカットキーなども、ユーザーの好みに応じてカスタマイズすることが可能です。

講義内での説明における一貫性・利便性のため下記の設定を推奨します。必要に応じて設定してください。

### 使用するBlenderのバージョン

- Blender 5.1系
  - 2026年4月時点での最新リリースは 5.1.0

![fig4](assets/2026_appendix/fig4.png)

スプラッシュスクリーンを3Dビューポート内を適当にクリックして消し、ウィンドウ左上、 __*Edit*__ → __*Preferences*__ から __*Preferences*__ ウィンドウを開きます。

![fig0-gif](assets/2026_appendix/fig0.gif)

### ユーザーインターフェース / 解像度、ツールチップ表示内容、言語表示

#### __*Resolution Scale*__

各自のノートPCの画面サイズや解像度に合わせて調整してください。

#### __*Tooltips*__

__*User Tooltips*__ と __*Python Tooltips*__ の両方にチェックを入れます。

#### __*Language*__

メニューやボタン表示などのユーザーインターフェースは英語表示を基本とし、ツールチップやエラー、アラート表示などのみ日本語にします。

__*Tooltips*__ と __*Reports*__ にのみチェックを入れます。

![fig4](assets/2026_appendix/fig0.png)

インターフェースを英語表示とするのは、この個所のツールチップの注釈で言及されている通りの理由です。講義内でも基本的に英語での呼称を優先します。

### 入力装置系

ノートPCの持参が前提なので、キーボードのNumpadキーの置き換えおよび、一部のマウスボタン操作をタッチパッド + キーボード操作に置き換える設定をします（マウスを持参している人は __*Emulate 3 Button Mouse*__ に関しては任意でOK）。

![fig4](assets/2026_appendix/fig2.png)

### アドオン

デフォルトでビルトインされているアドオンをいくつか有効化します。

検索ボックスに、「node」と入力して出てくる __*Node Wrangler*__ アドオンにチェックを入れます。

![fig4](assets/2026_appendix/fig1.png)

### 設定の自動保存機能のオフと現在の設定の保存

__*Preferences*__ ウィンドウ左下のボタンをクリックすると出てくる __*Auto-Save Preferences*__ のチェックを外し、表示された __*Save Preferences*__ をクリックして現在の設定を保存します。

![fig1-gif](assets/2026_appendix/fig1.gif)


## Blenderがウェブサイトからダウンロードできない・ダウンロードしたファイルを開けない・インストールできない、など

### ダウンロードできない・ダウンロードしたファイルを開けない

Windows及びウェブブラウザのセキュリティ設定を確認してください。

（＊参考： https://www.printform.jp/support/dl_info_edge.htm ）

### コンピューターの仕様の確認

Microsoft Surface Laptopなど、CPUのアーキテクチャが異なる場合は、合致したBlenderをダウンロード / インストールする必要があります。

「設定」アプリ → __*システム*__ → __*バージョン情報*__ を開き__*デバイスの仕様*__ のプロセッサの項目を確認します。プロセッサがIntel製のもの以外の場合は、ダウンロードページの「macOS, Linux, and other versions」とあるセレクトボックスからARMプロセッサ版を選択してダウンロードしてください。

![fig5](assets/2026_appendix/fig5.jpg)

### BlenderをWindowsに直接インストールせずに使う

前述のセキュリティ設定の関係等でインストーラーを実行できない場合や、異なるバージョンのBlenderを並行して使用したい場合などには、ポータブル版のBlenderを利用できます。ダウンロードページの「macOS, Linux, and other versions」とあるセレクトボックスから使用しているCPUアーキテクチャの「Portable (.zip)」を選択してダウンロードし、zipファイルを解凍します。

![fig6](assets/2026_appendix/fig6.jpg)

解凍したフォルダの中にある「blender.exe」もしくは「blender-launcher.exe」を開きます。

## Blenderのリセット

__*Preferences*__ の意図しない変更で挙動がおかしくなりかつ変更点が不明な場合などに、デフォルト（インストール時から何も変更を加えていない __*Preferences*__ の状態）の設定をロードしなおすことができます。

- __*Edit*__ → __*Preferences*__ からウィンドウを開きます
- __*Preferences*__ からウィンドウ左下の __*Save & Load*__ ボタン（横三本線のアイコン）をクリックし、__*Load Factory Preferences*__ を選択します。
- 確認のダイアログが開くので、__*Load*__ をクリックして選択します。
- 必要に応じて、ウィンドウ左下の __*Save Preferences*__ ボタンをクリックして、変更を保存します。
- Blender を一度終了し、再度開きなおします。

![2025_fig1](assets/2025_appendix/fig1.gif)

