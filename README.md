このプラグインはRhinocerosとillustratorの同期を行うためのプラグインです。
現状ではRhino7とIllustrator30で動作を確認しています。

現在は0.2が最新です。
0.2のフォルダに入っているzipファイルをダウンロード、解答してください。

準備の説明

※Rhino7 Illustratorが導入されていることを前提とします。

1. RhinoAISYncPlugin.rhiを実行(ダブルクリック)します。
これによりRhino側にプラグインがインストールされます。

2. ZXP Installerをダウンロード(インターネット上より)

3. ダウンロードしたZXP InstallerでRhinoAISyncAI.zxpを追加

使い方
Rhino側
1. StartRhinoAISyncコマンドを実行
2. コマンドの指定に沿って数字などを指定
※この時点でillustrator側に変更などが反映されるようになっています。
3. RhinoAIFullSyncコマンドで形状の情報をもう一度送信しなおすことができます。

Illustrator側
1. ドキュメントを開き、window/extension/RhinoAILivesyncを選択。
2. 出てきたwindowの同期を開始をクリック
※ここで同期が行われます。

Rhino側コマンドの説明

OpenRhinoAISyncPanel
同期設定やStartなどを含んだパネルを開きます。

CloseRhinoAISyncPanel
パネルを閉じます。

StartRhinoAISync
同期を開始します。
いちいち同期範囲と縮尺を指定しなければなりません。

StopRhinoAISync
同期を終了します。

RhinoAIFullSync
全てを再同期しなおします。

SetRhinoAIExportPanel
同期する範囲を設定します。

SetRhinoAIExportScale
同期する縮尺を設定します。

SetRhinoAIExportSettingAll
上記すべての設定を行います。

注意
・同期範囲の基準はRhino側「同期する範囲」の左上、illustrator側選択しているアートボードの左上です。

・テキスト、ハッチングなどには対応していません。
(予定)
・色や線種幅は意図的に出力しないこととしています。illsutrator側でアピアランスを調整してください。
・joinやtrim、splitなどで曲線を編集した際はアピアランスが引き継がれません。
今のところ、処理がややこしくなり、バグが発生するのを防ぐためです。
どちらがいいか意見をください。

ver0.2 作成日 2026/11/24　森翔一
