# cafep

AI エージェントと開発の道具を列に並べて使うデスクトップアプリ cafep の配布物(Windows・macOS)です。
ソースコードはここにはありません。

## cafep でできること

- 作業ごとに「列」を作り、列の中に Claude のチャット・ターミナル・エディタ・Git・ブラウザを縦に並べる
- 列は手元の PC のほか、ssh や Tailscale でつないだ Linux の機械(GPU のサーバ・WSL など)の上でも動く
- 列ごとに使うアカウント(Claude・GitHub・Google Drive など)を選べる

## 入れ方

(gh を使わずに入れるコマンドを、ここに書きます。いま作っています)

## 配布物の確かめ方

各 Release には次のものを置きます。

- Windows・macOS の zip と、ホストの実行ファイル
- `version.json`: 版と、各ファイルの SHA-256
- `version.json.sig`: cafep の鍵(ed25519)による `version.json` の署名

更新のスクリプトと cafep の中の更新は、取得した `version.json` の署名を cafep に入っている公開鍵で確かめ、
次に zip の SHA-256 を確かめてから入れます。どちらかが合わなければ入れません。

公開鍵: (鍵を作った後にここに書きます)

## Channels

- **Nightly**: 毎日自動で作る開発中の版。タグは `nightly-<版>`
- **Stable**: 落ち着いた版(1.0 から出す予定)
