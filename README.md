# cafep

AI エージェントと開発の道具を列に並べて使うデスクトップアプリ cafep の配布物(Windows・macOS)です。
ソースコードはここにはありません。

## cafep でできること

- 作業ごとに「列」を作り、列の中に Claude のチャット・ターミナル・エディタ・Git・ブラウザを縦に並べる
- 列は手元の PC のほか、ssh や Tailscale でつないだ Linux の機械(GPU のサーバ・WSL など)の上でも動く
- 列ごとに使うアカウント(Claude・GitHub・Google Drive など)を選べる

## 入れ方(GitHub のアカウントは要りません)

### Windows(Windows 10 / 11。x64 と ARM64)

PowerShell を開き、次の 2 行を順に打ちます。1 行目で更新のスクリプトを落とし、2 行目で動かします。

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072; $ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -UseBasicParsing https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.ps1 -OutFile $env:TEMP\update-cafep.ps1
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\update-cafep.ps1
```

`%LOCALAPPDATA%\cafep\app` に入り、デスクトップに「cafep」と「cafep を更新」ができて、cafep が起動します。管理者の権限は要りません。
Windows の版には、まだ OS の署名(Authenticode)がありません。初めて開くときに SmartScreen の警告が出たら、「詳細情報」→「実行」で開けます。

### macOS(Apple シリコン)

ターミナルで次を打ちます。

```bash
curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.sh -o "$TMPDIR/update-cafep.sh" && /bin/bash "$TMPDIR/update-cafep.sh"
```

`~/Applications/cafep` に入り、cafep が起動します。mac の版は Developer ID で署名し、Apple の公証を通しています。

## 更新

新しい Nightly が出ると、cafep の画面の右下に知らせが出ます。「更新する」で入ります。
Windows はデスクトップの「cafep を更新」、mac は `~/Applications/cafep/cafep を更新.command` でも更新できます。

## 配布物の確かめ方

各 Release には次のものを置きます。

- Windows・macOS の zip と、ホストの実行ファイル
- `version.json`: 版と、各ファイルの SHA-256
- `version.json.sig`: cafep の鍵(ed25519)による `version.json` の署名

更新のスクリプトと cafep の中の更新は、取得した `version.json` の署名を cafep に入っている公開鍵で確かめ、
次に zip の SHA-256 を確かめてから入れます。どちらかが合わなければ入れません。

公開鍵(鍵の ID `ae26edbd87682e13`): `ribtvYdoLhP2g9fChEta00FecDZwVs4Jz6M7B6zOQlU=`

最初に落とす更新のスクリプトだけは、GitHub の HTTPS を信じて受け取ります。その後は、スクリプトに入っている公開鍵で確かめます。

## Channels

- **Nightly**: 毎日自動で作る開発中の版。タグは `nightly-<版>`
- **Stable**: 落ち着いた版(1.0 から出す予定)
