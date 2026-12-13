Battlespire 日本語化パッチ v1.0
=====================================
対象: GOG版「An Elder Scrolls Legend: Battlespire」(DOSBox 0.74 で起動する版 / GAME.EXE V1.5)
※Steam版は動作対象外です。

■ このパッチの方式
・元のゲームファイル(GAME.EXE、FONT*.FNT、TEXT.RSC、TXT.BSA、CLASS*.SCL)は一切書き換えません。
・インストールすると、別名の新しいファイルを作ります。
    GAME_JP.EXE            ... GAME.EXE の改造コピー(元と同じフォルダ)
    GAMEDATA\JFNT0001〜0010.FNT, jtxt.rsc, jtx.bsa, jlevel.txt, CLASS*.JCL ... 日本語フォント/文章/クラス定義
・cloud_saves\GAMEDATA に自作クラス(CLASS*.SCL)がある場合は、その日本語版 CLASS*.JCL もそこに作ります。
  (アンインストールで削除されます。元の .SCL は変更しません。)
・日本語版は _jp\play_jp.bat から起動します。GOG版標準の設定ファイル(dosbox_battlespire.conf)と DOSBox
  をそのまま使います。元のゲームの起動方法は今まで通り使えます。
・パッチに入っているのは日本語の訳文・差分データ・スクリプトだけです。
  ゲーム本体のデータは含まれません。フォントは、東雲・美咲の文字の形から作ったビットマップ
  (data\jp16.bin / jp8.bin)を同梱し、インストール時に元の FONT*.FNT へ足した JFNT*.FNT を作ります。

■ インストール
1. GAME.EXE と DOSBOX フォルダがあるフォルダ(例: C:\GOG game\Battlespire)に、zip の _jp フォルダごとコピーします。
2. _jp\install.bat を実行します。3つのステップがすべて Created: と出れば成功です。
   (ダウンロードしたファイルのため、Windows の警告が出たら内容を確認して「実行する」を選びます。)
3. _jp\play_jp.bat で起動します。

■ アンインストール
_jp\uninstall.bat を実行すると、インストールで作った新しいファイルだけを削除します。
その後 _jp フォルダを削除すれば、完全に元の状態です。元のファイルは一度も変更していません。
(セーブデータは元のゲームと同じ cloud_saves を使います。)

■ 謎解き・合言葉について(重要)
・ゲーム中には、キーボードで答えや合言葉を入力して進める謎解きがあります。
・入力する答えは、元のゲームと同じ英語(アルファベット)のままです。日本語で入力しても通りません。
・謎の文章や会話は日本語になっていますが、答えにあたる言葉は、訳さずに英語のまま「」や引用符の中に
  示してあります。日本語の訳文から答えが分かりにくいときは、英語の綴りを入力してください。
・入力には、半角英数の入力状態(日本語入力はオフ)を使ってください。
・答えが分からないときは、元のゲームの攻略情報(英語の原文)も参考になります。

■ 既知の制限
・持ち物画面左側の「Hand to hand damage」「Helm」などの項目や、上部のタブ(Weapons/Magic など)、
  メニューの一部の画像は、画像として描かれているため英語のままです。
・マルチプレイ関連のメニュー・メッセージは翻訳していません。
・固有名詞や用語の表記は、既存の The Elder Scrolls シリーズの日本語版で使われている表記と異なる場合があります
  (表記ゆれ)。
・Sigil(印章)の名前の一部(例: Doht Sigil)は英語のままです。
・既存のセーブデータに保存済みの持ち物名は、元のまま英語で表示されます(新しく始めたゲームでは日本語になります)。

■ 使用フォント
・東雲フォント(Shinonome) 原作: Yasuyuki Furukawa氏 / 改良・保守: /efont/ (Efont Open Laboratory)
・美咲フォント(Misaki gothic 2nd) 作者: 門真 なむ氏 https://littlelimit.net/font.htm

■ クレジット
・企画・テスト・監修: Τοne θωσ (X: @tone0555)
・翻訳・パッチ作成: Claude (Anthropic)
・フォント: 東雲フォント(Yasuyuki Furukawa氏、/efont/) / 美咲フォント(門真 なむ氏)
・原作: An Elder Scrolls Legend: Battlespire (Bethesda Softworks)。本パッチは非公式のファン制作です。

■ 免責事項
本パッチの導入は自己責任でお願いします。
