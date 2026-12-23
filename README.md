# cafep

AI エージェントと開発の道具を列に並べて使うデスクトップアプリ cafep の配布物(Windows・macOS)です。
ソースコードはここにはありません。

## cafep でできること

- 作業ごとに「列」を作り、列の中に Claude のチャット・ターミナル・エディタ・Git・ブラウザを縦に並べる
- 列は手元の PC のほか、ssh や Tailscale でつないだ Linux の機械(GPU のサーバ・WSL など)の上でも動く
- 列ごとに使うアカウント(Claude・GitHub・Google Drive など)を選べる

## 動く環境

- Windows 10 / 11(x64 と ARM64)
- macOS 13(Ventura)以降の Apple シリコンの mac(M1 以降)。Intel の mac の版はありません

## 入れ方

**Release のファイルを手で落とす必要はありません。** 下のコマンドが、その PC に合うものを選んで落とし、署名を確かめてから入れます。
画面(クライアント)と、列を動かすホストは 1 つにまとまっているので、別々に入れる必要はありません。GitHub のアカウントも要りません。

### Windows

1. スタートメニューで「PowerShell」を探して開きます。管理者として開く必要はありません。
2. 次の 2 行を、1 行ずつ貼り付けて Enter を押します。1 行目で入れるためのスクリプトを落とし、2 行目で動かします。

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072; $ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -UseBasicParsing https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.ps1 -OutFile $env:TEMP\update-cafep.ps1
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\update-cafep.ps1
```

3. 終わると cafep が起動します。次からは、デスクトップかスタートメニューの「cafep」で開きます。
   - SmartScreen の警告が出たら、「詳細情報」→「実行」で進めます(Windows の版には、まだ OS の署名がありません)
4. 初めての PC では、cafep の画面に出る「この PC のホストを入れる」を押します(下の「起動したら」)。

入る場所は `%LOCALAPPDATA%\cafep\app` です。x64 と ARM64 は自動で見分けます。

### macOS

1. 「ターミナル」を開きます(Spotlight で「ターミナル」と打つと出ます)。
2. 次の 1 行を貼り付けて Enter を押します。

```bash
curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.sh -o "$TMPDIR/update-cafep.sh" && /bin/bash "$TMPDIR/update-cafep.sh"
```

3. 終わると cafep が起動します。次からは、ホームの「アプリケーション」フォルダの `cafep.app` で開きます。
4. 初めての mac では、「この PC のホストを入れる」を押します(下の「起動したら」)。

入る場所は `~/Applications/cafep` です。

### 起動したら

1. 「この PC のホストを入れる」を押します。ホストは列を動かす裏方で、cafep を閉じても列の作業を続けます。1 台の PC だけで使うときも要ります。
2. 「Claude CLI を入れる」が出たら押します。cafep が使う版の Claude Code が入ります。
3. 設定の「ホスト・アカウント」の「アカウントを追加」で、Claude にログインします。
4. 「新しい列」で作業するフォルダを選ぶと、チャットやターミナルが使えます。

### Stable と Nightly

何も付けなければ、落ち着いた版の Stable が入ります。毎日の開発中の版(Nightly)を使うときは、Windows は 2 行目、macOS は 1 行の最後に
` -Channel nightly` を足します。後から設定の「アップデート」でも替えられます。

## 版の種類(受け取る版)

- **Stable**: Nightly のうち、使って問題の無かった版を選んで出す落ち着いた版です。タグは `stable-<版>`(例 `stable-0.7.459`)。
  新しく入れると Stable が入ります
- **Nightly**: 毎日自動で作る開発中の版です。タグは `nightly-<版>`(例 `nightly-0.7.459`)。自動の試験を通ったものだけが出ます

どちらを受け取るかは、cafep の設定の「アップデート」の「受け取る版」でいつでも切り替えられます。Nightly から Stable に
切り替えたときは、いまより古い版には戻さず、Stable が追いつくまで待ちます。

タグ `stable` と `nightly` の Release は、それぞれの最新の版を指す札です(`version.json` と署名だけを置きます。更新のスクリプトが
読みます)。

## 更新

受け取る版(Stable か Nightly)の新しい版が出ると、cafep の窓の上のほうに知らせが出ます。「更新する」を押すか、設定の「アップデート」で自動にできます。
Windows はスタートメニューの「cafep」のフォルダの「cafep を更新」、mac は `~/Applications/cafep/cafep を更新.command` でも更新できます。

## Release の物

Release に並ぶファイルは、入れるときと更新のときに cafep が使うものです。手で落とす必要はありません(上の「入れ方」)。
それぞれの役目は次のとおりです。

| 物 | 中身 |
|---|---|
| `cafep-win-x64.zip`・`cafep-win-arm64.zip` | Windows の cafep(x64・ARM64) |
| `cafep-win-x64-app.zip`・`cafep-win-arm64-app.zip`(`*-app.zip`) | 差分の更新の部品。前の版から変わった所だけを入れて、更新を速くします |
| `cafep-mac-arm64.zip` | mac の cafep(Apple シリコン) |
| `cafep-host-macos-arm64.tar.gz` | mac で列を動かすホスト(cafep が mac に入れて使います) |
| `*.sha256` | それぞれの物の SHA-256 |
| `update-cafep.ps1`・`update-cafep.sh` | 入れる・更新するスクリプト(Windows・mac) |
| `make-local-signing-cert.sh` | mac で、Developer ID の署名の無い前の版を使っていて、更新のたびにキーチェーンのパスワードを聞かれるときに、その mac の中だけで使う署名の証明書を作るスクリプト。今の版(Developer ID の署名あり)では要りません |
| `hostclient-win-x64.exe`・`hostclient-win-arm64.exe`(`hostclient-*.exe`) | cafep の開発の試験に使うコマンドラインの道具。使うときには要りません |
| `version.json`・`version.json.sig` | 版の情報(物の SHA-256 と受け取る版)と、その署名 |

## 消し方

消すためのスクリプトはありません。次の順に手で消します。列の中身(会話・ターミナル)、設定、cafep に入れたアカウントの
ログインもすべて消えます。

### Windows

1. cafep を閉じます(窓を閉じても、列はこの PC のホストで動き続けます)
2. この PC のホストを入れていれば、PowerShell で常駐の登録を外し、ホストを止めます

   ```powershell
   Get-ChildItem "$env:LOCALAPPDATA\cafep\bin" -Recurse -Filter cafep-host.exe | Select-Object -First 1 | ForEach-Object { & $_.FullName uninstall }
   ```

3. PC を再起動します(列の中で動いていたものが止まります)
4. PowerShell で、入った物・設定・データ・ショートカットを消します

   ```powershell
   Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\cafep", "$env:APPDATA\cafep", (Join-Path ([Environment]::GetFolderPath('Programs')) 'cafep'), (Join-Path ([Environment]::GetFolderPath('Desktop')) 'cafep.lnk')
   ```

   `%LOCALAPPDATA%\cafep` は cafep とホストとそのデータ、`%APPDATA%\cafep` は設定と列の並び、残りはスタートメニューの「cafep」の
   フォルダとデスクトップの「cafep」です。タスクバーに留めた「cafep」は、右クリックの「タスクバーからピン留めを外す」で外します

### macOS

1. cafep を終了します(⌘Q)
2. この mac のホストを入れていれば、ターミナルで常駐の登録(LaunchAgent)を外し、ホストを止めます

   ```bash
   ~/.local/bin/cafep-host uninstall
   ```

3. mac を再起動します(列の中で動いていたものが止まります)
4. ターミナルで、入った物・設定・データを消します

   ```bash
   rm -rf ~/Applications/cafep ~/Applications/cafep.app "$HOME/Library/Application Support/cafep" "$HOME/Library/Application Support/cafep-host" ~/Library/Logs/cafep ~/.local/bin/cafep-host
   ```

5. 「キーチェーンアクセス」で、ログインのキーチェーンの「cafep Safe Storage」と「cafep-host」の項目を消します。
   `make-local-signing-cert.sh` を使ったときは、証明書「cafep local signing」も消します。Dock に留めた cafep は Dock の外へ
   ドラッグして外します

## 確かめていること

- 各 Release の `version.json` には、cafep の鍵(ed25519)の署名 `version.json.sig` が付いています。`version.json` には、
  Release の物すべての SHA-256 と、受け取る版(`channel`: `stable` か `nightly`)が書かれています
- 更新のスクリプトは、スクリプトの中の公開鍵で署名を確かめ、`channel` が選んだ受け取る版と同じかを確かめ、落とした物の
  SHA-256 を照らしてから入れます。合わないときは入れず、いまの版のまま止まります。いまより古い版には下げません
- 札(`stable`・`nightly`)の `version.json` には署名の期限(`expires`。署名から 14 日。公開の側が毎日延ばします)があります。
  期限を過ぎた札は、公開が止まっているか置き場が書き換えられたおそれがあるので、入れずに cafep の画面で知らせます
- 公開鍵(鍵の ID `3fa23c70674b5d23`): `P6I8cGdLXSMgpQXkfeaHu/JvfpjQ6aoZNEcLASemSY0=`(2026-12-04 から 12-16 まで並べていた古い鍵 `ae26edbd87682e13` は外した)

最初に落とす更新のスクリプトだけは、GitHub の HTTPS を信じて受け取ります。そのスクリプトが、以後のすべてを署名で確かめます。

## 署名(OS の)

Windows の版には、まだ Authenticode の署名がありません。初めて動かすときに SmartScreen の警告が出たら、「詳細情報」→「実行」で
進めてください(中身は上の cafep の鍵の署名で確かめています)。mac の版は Developer ID で署名し、Apple の公証を通しています。

## 不具合の知らせ

このリポジトリの [Issues](https://github.com/akibecolor/cafep-releases/issues) に書いてください。cafep の版(設定の
「アップデート」の「いまの版」)、OS とその版、起きたことと手順を添えてください。秘密(トークン・パスワード・資格情報)は
書かないでください。

## 利用の条件

今は無料で使えます(個人・法人とも。商用の作業にも)。ほかの人へ配ったり売ったりすることはできません。将来、つなぐホストの数・
同時に動かす列の数などに応じた有償の条件を設けることがあり、そのときは少なくとも 30 日前に知らせます。保証はありません。
全文は [LICENSE.md](LICENSE.md) を見てください。

---

## English (short)

cafep is a desktop app that lays out columns for Claude, terminals, editors, Git and a browser. Columns can run on this PC or
on Linux machines reached over ssh or Tailscale (a GPU server, WSL, ...), and each column can use its own accounts (Claude,
GitHub, Google Drive, ...). This repository only hosts releases; the source code is not here.

- **Requirements**: Windows 10 / 11 (x64 and ARM64), or macOS 13 (Ventura) or later on Apple silicon (M1 or later). There is
  no build for Intel Macs.
- **Channels**: **Stable** is a Nightly build that was used without problems and promoted by hand (tags `stable-<version>`,
  e.g. `stable-0.7.459`). New installs get Stable. **Nightly** is built automatically every day from the development branch
  (tags `nightly-<version>`, e.g. `nightly-0.7.459`). Switch in Settings > Update ("受け取る版"); switching never downgrades
  (it waits until Stable catches up). The releases tagged `stable` and `nightly` are pointers to the latest version of each
  channel (only `version.json` and its signature).
- **Install** (no GitHub account needed): run the commands above in Windows PowerShell or the macOS Terminal. Add
  `-Channel nightly` to get Nightly from the start. Windows installs into `%LOCALAPPDATA%\cafep\app` (no administrator rights)
  and adds "cafep" to the desktop and a "cafep" folder to the Start menu with "cafep" and "cafep を更新" (Update cafep). macOS
  installs into `~/Applications/cafep` and adds `~/Applications/cafep.app`.
- **First start**: you do not need to download any release file by hand; the client and the host that runs columns come together.
  Click "この PC のホストを入れる" (install the host on this PC), then "Claude CLI を入れる" (install Claude Code) if it is shown,
  add your Claude account in Settings, and create a column with "新しい列" (new column).
- **Update**: cafep shows a notice at the top of the window when a new version of your channel is out ("更新する" = Update, or turn
  on automatic updates in Settings > Update). You can also run "cafep を更新" from the Start menu (Windows) or
  `~/Applications/cafep/cafep を更新.command` (macOS).
- **Release assets** are not meant to be downloaded by hand; the install script picks what this PC needs and verifies it.
  `*-app.zip` are delta update parts, `cafep-host-macos-arm64.tar.gz` is the host that runs columns on a Mac,
  `make-local-signing-cert.sh` makes a local code-signing certificate for older Mac builds without a Developer ID signature
  (not needed now), and `hostclient-*.exe` is a command-line tool for cafep's own tests (not needed to use cafep).
- **Uninstall**: there is no uninstall script. Quit cafep, unregister the host if you installed it
  (`cafep-host.exe uninstall` under `%LOCALAPPDATA%\cafep\bin\<version>\` on Windows, `~/.local/bin/cafep-host uninstall` on
  macOS), restart, then delete the folders listed in "消し方" above. This removes your columns, settings and logins too.
- **Verification**: every release has `version.json.sig`, an ed25519 signature of `version.json`, which lists the SHA-256 of
  every asset and the channel. The update script verifies the signature with its embedded public key, the channel, and the
  SHA-256 of what it downloads, and installs nothing if they do not match. Only the first script you download is trusted
  through GitHub's HTTPS; from then on, everything is checked with the signature.
- The pointer releases carry an expiry (`expires`, 14 days, renewed daily). An expired pointer is not installed; cafep shows a
  notice instead (the publishing may have stopped or been tampered with).
- Windows builds are not Authenticode-signed yet (SmartScreen may warn: "More info" > "Run anyway"). macOS builds are signed
  with a Developer ID and notarized.
- **Bug reports**: open an issue in this repository with the cafep version (Settings > Update), your OS and what happened.
  Do not include secrets (tokens, passwords, credentials).
- **Terms of use**: free to use for now (including commercial work); no redistribution; paid terms may be introduced later
  with at least 30 days' notice; no warranty. See [LICENSE.md](LICENSE.md).
