# cafep

AI エージェントと開発の道具を列に並べて使うデスクトップアプリ cafep の配布物(Windows・macOS)です。
ソースコードはここにはありません。

## cafep でできること

- 作業ごとに「列」を作り、列の中に Claude のチャット・ターミナル・エディタ・Git・ブラウザを縦に並べる
- 列は手元の PC のほか、ssh や Tailscale でつないだ Linux の機械(GPU のサーバ・WSL など)の上でも動く
- 列ごとに使うアカウント(Claude・GitHub・Google Drive など)を選べる

## 版の種類(受け取る版)

- **Stable**: Nightly のうち、使って問題の無かった版を選んで出す落ち着いた版です。タグは `stable-<版>`(例 `stable-0.7.383`)。
  新しく入れると Stable が入ります
- **Nightly**: 毎日自動で作る開発中の版です。タグは `nightly-<版>`(例 `nightly-0.7.390`)。自動の試験を通ったものだけが出ます

どちらを受け取るかは、cafep の設定の「アップデート」の「受け取る版」でいつでも切り替えられます。Nightly から Stable に
切り替えたときは、いまより古い版には戻さず、Stable が追いつくまで待ちます。

タグ `stable` と `nightly` の Release は、それぞれの最新の版を指す札です(`version.json` と署名だけを置きます。更新のスクリプトが
読みます)。

## 入れ方(GitHub のアカウントは要りません)

### Windows(Windows 10 / 11。x64 と ARM64)

PowerShell を開き、次の 2 行を順に打ちます。1 行目で更新のスクリプトを落とし、2 行目で動かします。

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072; $ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -UseBasicParsing https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.ps1 -OutFile $env:TEMP\update-cafep.ps1
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\update-cafep.ps1
```

`%LOCALAPPDATA%\cafep\app` に入り、デスクトップに「cafep」、スタートメニューの「cafep」のフォルダに「cafep」と「cafep を更新」が
できて、cafep が起動します。管理者の権限は要りません。入るのは Stable です。最初から Nightly を受け取るときは、2 行目の最後に ` -Channel nightly` を足します。

### macOS(Apple シリコン)

ターミナルで次を打ちます。

```bash
curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.sh -o "$TMPDIR/update-cafep.sh" && /bin/bash "$TMPDIR/update-cafep.sh"
```

`~/Applications/cafep` に入り、cafep が起動します。入るのは Stable です。最初から Nightly を受け取るときは、最後の
`"$TMPDIR/update-cafep.sh"` の後に ` -Channel nightly` を足します。

## 更新

受け取る版(Stable か Nightly)の新しい版が出ると、cafep の画面の右下に知らせが出ます。「更新する」を押すか、設定の「アップデート」で自動にできます。
Windows はスタートメニューの「cafep」のフォルダの「cafep を更新」、mac は `~/Applications/cafep/cafep を更新.command` でも更新できます。

## 確かめていること

- 各 Release の `version.json` には、cafep の鍵(ed25519)の署名 `version.json.sig` が付いています。`version.json` には、
  Release の物すべての SHA-256 と、受け取る版(`channel`: `stable` か `nightly`)が書かれています
- 更新のスクリプトは、スクリプトの中の公開鍵で署名を確かめ、`channel` が選んだ受け取る版と同じかを確かめ、落とした物の
  SHA-256 を照らしてから入れます。合わないときは入れず、いまの版のまま止まります。いまより古い版には下げません
- 札(`stable`・`nightly`)の `version.json` には署名の期限(`expires`。署名から 14 日。公開の側が毎日延ばします)があります。
  期限を過ぎた札は、公開が止まっているか置き場が書き換えられたおそれがあるので、入れずに cafep の画面で知らせます
- 公開鍵(鍵の ID `3fa23c70674b5d23`): `P6I8cGdLXSMgpQXkfeaHu/JvfpjQ6aoZNEcLASemSY0=`(2026-12-04 から 12-16 まで並べていた古い鍵 `ae26edbd87682e13` は外した)

最初に落とす更新のスクリプトだけは、GitHub の HTTPS を信じて受け取ります。

## 署名(OS の)

Windows の版には、まだ Authenticode の署名がありません。初めて動かすときに SmartScreen の警告が出たら、「詳細情報」→「実行」で
進めてください(中身は上の cafep の鍵の署名で確かめています)。mac の版は Developer ID で署名し、Apple の公証を通しています。

---

## English (short)

cafep is a desktop app that lays out columns for Claude, terminals, editors, Git and a browser (Windows and Apple silicon macOS).
This repository only hosts releases.

- **Stable**: Nightly builds that were used without problems and promoted by hand (tags `stable-<version>`). New installs get
  Stable. **Nightly**: built automatically every day from the development branch (tags `nightly-<version>`). Switch in
  Settings > Update ("受け取る版"); switching never downgrades (it waits until Stable catches up).
- The releases tagged `stable` and `nightly` are pointers to the latest version of each channel (only `version.json` and its
  signature).
- Install without a GitHub account: run the commands above (Windows PowerShell or macOS Terminal). Add `-Channel nightly` to
  get Nightly from the start.
- Every release has `version.json.sig`, an ed25519 signature of `version.json`, which lists the SHA-256 of every asset and the
  channel. The update script verifies the signature with its embedded public key, the channel, and the SHA-256 of what it
  downloads, and installs nothing if they do not match.
- The pointer releases carry an expiry (`expires`, 14 days, renewed daily). An expired pointer is not installed; cafep shows a
  notice instead (the publishing may have stopped or been tampered with).
- Windows builds are not Authenticode-signed yet (SmartScreen may warn: "More info" > "Run anyway"). macOS builds are signed
  with a Developer ID and notarized.
