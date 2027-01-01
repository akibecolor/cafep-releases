# 困ったとき・よくある質問

## 入れるとき

**SmartScreen の警告が出た(Windows)**
「詳細情報」→「実行」で進めます。Windows の版には、まだ OS の署名(Authenticode)がありません。中身は、入れるスクリプトが cafep の
署名で確かめています([署名の確かめ方](releases.md#署名の確かめ方))。

**「署名が合いません」「SHA-256 が合いません」と出て止まった**
何も入っていません。時間をおいてもう一度試し、続くときは [Issues](https://github.com/akibecolor/cafep-releases/issues) で知らせて
ください。

**「版のフォルダを作れません」と出て止まった(Windows)**
展開したばかりのファイルを、ウイルス対策などのソフトが調べている間に起きることがあります。数分待って、同じ 2 行をもう一度打って
ください。管理者として開く必要はありません。更新のときに出た場合、いまの版はそのまま使えます。何度も続くときは、ウイルス対策の
ソフトの記録に cafep が出ていないかを見てください。会社の PC なら、管理している人に「`%LOCALAPPDATA%\cafep` の中でフォルダの名前を
変えられない」と伝えてください。

**「この PC のホストを入れる」が失敗した**
画面に、通らなかった段と直し方が出ます。直してから「もう一度入れる」を押します。Git が入っていないときは、
[入れ方](../README.md#入れ方) の Git の行を見て入れてください。

## 使っているとき

**ホストが「切断」になる・列が動かない**
自動でつなぎ直します。戻らないときは、この PC なら「ホストを起動」を押します。別の機械なら
[うまく動かないとき](hosts.md#うまく動かないとき) を見てください。「ホストを起動しています…」と出ている間は待ちます。

**文字を打っても送られない・「見るだけ」と出る**
ほかの PC の cafep が、同じホストを操作しています。「操作を引き取る」を押します。

**Claude が答えない**
チャットの「…」のメニューの「列を起動し直す(Claude とターミナル)」を押します。会話は続きから始まります。

**「Claude Code が古い」「見つかりません」と出る**
「入れる」を押します。動いている列には、起動し直したときから効きます。

**「再認証が必要です」と出る**
ログインやトークンの期限が切れています。その場のボタンで直します。

**会社のネットワークで「Connection dropped (ECONNRESET)」などと出る**
外に出るのにプロキシが要るネットワークでは、Claude が外に届かないことがあります。プロキシのアドレスを環境変数 `HTTPS_PROXY`
(要れば `HTTP_PROXY`・`NO_PROXY`)に入れてください。アドレスは、ネットワークを管理している人に確かめます。

- Windows は、スタートメニューの「環境変数を編集」のユーザー環境変数に入れ、サインインし直します。Windows の設定の「プロキシ」だけ
  では、Claude Code に届きません
- Mac と Linux のホストは、ログインシェルの設定(`~/.zprofile`・`~/.profile` など)で `export` し、ホストを起動し直します
- 入れた後、動いている列は「列を起動し直す(Claude とターミナル)」で新しい設定になります
- 列の Claude に渡るのは 1.0.532 からです。それより前の版は、更新してください
- プロキシのアドレスにパスワードを書くと、列の Claude が動かすコマンドから見えることがあります

## 更新できないとき

- 設定の「アップデート」の「今すぐ確認」を押すと、理由が出ます。「ログを開く」で詳しい記録も見られます
- 「更新の情報が古くなっています」: 置き場の情報の期限が切れているので、念のため入れずに止まっています。いまの版はそのまま使えます
- 窓で様子を見ながら更新するときは、Windows はスタートメニューの「cafep を更新」、Mac は `~/Applications/cafep` の
  「cafep を更新.command」
- 前の版に戻すときは、PowerShell かターミナルで次を打ちます

  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\cafep\app\update-cafep.ps1" -Rollback
  ```

  ```bash
  /bin/bash ~/Applications/cafep/update-cafep.sh -Rollback
  ```

  Linux は `~/.local/share/cafep-app/update-cafep-linux.sh --rollback` です(1.0.576 以降)

## ログの場所

| もの   | Windows                               | Mac                               | Linux                                 |
| ------ | ------------------------------------- | --------------------------------- | ------------------------------------- |
| ホスト | `%LOCALAPPDATA%\cafep\logs`           | `~/Library/Logs/cafep`            | `~/.local/state/cafep/logs`           |
| 更新   | `%LOCALAPPDATA%\cafep\app\update.log` | `~/Applications/cafep/update.log` | `~/.local/share/cafep-app/update.log` |

## 不具合・要望を知らせる

[Issues の「New issue」](https://github.com/akibecolor/cafep-releases/issues/new/choose) から、ひな形を選んで書いてください
(GitHub のアカウントが要ります)。日本語でも英語でも構いません。

- **Issues は誰でも読めます。** トークン・パスワード、会社やお客さまの名前は書かないでください
- ログは、頼まれるまで付けなくて大丈夫です。要るときは、設定の「診断」の「診断の束を作る」で、ログと状態を 1 つの zip にできます。
  どこにも送らず、PC に保存するだけです。秘密の形をした文字とメールアドレスは伏せますが、機械やフォルダの名前は残るので、添える前に
  中を見てください
- 資格情報が漏れるといった安全に関わる問題は、Issues でなく [非公開の報告](security.md#安全に関わる問題の知らせ方) へ

## よくある質問

**料金はかかりますか**
cafep は、今は無料です(商用の作業にも使えます)。条件は [LICENSE.md](../LICENSE.md) にあります。Claude を使う料金は、Anthropic との
契約によります。

**Anthropic の製品ですか**
いいえ。cafep は Anthropic の公式の製品ではありません。中で、Anthropic の Claude Code を動かします。

**Claude Code を先に入れておく必要はありますか**
ありません。cafep の「Claude CLI を入れる」で入ります。

**Stable と Nightly のどちらを使えばよいですか**
ふつうは Stable です。新しい機能を早く試したいときは Nightly にします。設定の「アップデート」の「受け取る版」でいつでも替えられます。
違いは [Stable と Nightly](releases.md#stable-と-nightly) にあります。

**Intel の Mac で使えますか**
使えません。画面もホストも、Apple シリコン(M1 以降)だけです。

**Linux で使えますか**
Linux は、列を動かすホストとして使えます([別の機械で動かす](hosts.md))。画面を出す cafep も、
x64 の試し版があります([入れ方](../README.md#linux試し版))。まだ Nightly だけで、Stable にはありません。

**cafep を閉じると、Claude は止まりますか**
止まりません。ホストが動かし続けます。PC が眠ったり電源が切れたりすると止まります。

**画面を英語にできますか**
できません。画面は日本語だけです。

## cafep を消す

消すためのスクリプトはありません。次の順に手で消します。**会話の記録・設定・cafep に入れたログインもすべて消えます。**
作業していたフォルダのファイルは消えません。

### Windows

1. cafep を閉じます(窓を閉じても、列はこの PC のホストで動き続けます)
2. PowerShell で、ホストの自動の起動を外して止めます

   ```powershell
   Get-ChildItem "$env:LOCALAPPDATA\cafep\bin" -Recurse -Filter cafep-host.exe | Select-Object -First 1 | ForEach-Object { & $_.FullName uninstall }
   ```

3. PC を再起動します(列の中で動いていたものが止まります)
4. PowerShell で、入ったもの・設定・データ・ショートカットを消します

   ```powershell
   Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\cafep", "$env:APPDATA\cafep", (Join-Path ([Environment]::GetFolderPath('Programs')) 'cafep'), (Join-Path ([Environment]::GetFolderPath('Desktop')) 'cafep.lnk')
   ```

5. タスクバーに留めた「cafep」は、右クリックの「タスクバーからピン留めを外す」で外します

### macOS

1. cafep を終了します(⌘Q)
2. ターミナルで、ホストの自動の起動を外して止めます

   ```bash
   ~/.local/bin/cafep-host uninstall
   ```

3. Mac を再起動します(列の中で動いていたものが止まります)
4. ターミナルで、入ったもの・設定・データを消します

   ```bash
   rm -rf ~/Applications/cafep ~/Applications/cafep.app "$HOME/Library/Application Support/cafep" "$HOME/Library/Application Support/cafep-host" ~/Library/Logs/cafep ~/.local/bin/cafep-host
   ```

5. 「キーチェーンアクセス」で、ログインのキーチェーンの「cafep Safe Storage」と「cafep-host」の項目を消します
   - 列の Claude のログインは、「Claude Code-credentials-」の後に英数字の付いた項目に残ります。cafep の外で Claude Code の設定の
     フォルダを分けて使っていなければ、これも消します。後ろに何も付かない「Claude Code-credentials」は、cafep の外で使う
     Claude Code のものです
   - `make-local-signing-cert.sh` を使ったときは、証明書「cafep local signing」も消します
6. Dock に留めた cafep は、Dock の外へドラッグして外します

### Linux の画面(試し版)

cafep を閉じ、次を打ちます。1 つ目がアプリ、2 つ目が画面の設定です。この PC にホストも入れたときは、次の「ssh でつないだ Linux の
ホスト」の手順でホストも消します。

```bash
rm -rf ~/.local/share/cafep-app ~/.local/share/applications/cafep.desktop ~/.local/share/icons/hicolor/*/apps/cafep.png
```

```bash
rm -rf ~/.config/cafep
```

### ssh でつないだ Linux のホスト

その機械に入り、次を順に打ちます。列で動いているものを止めるため、2 つ目の前に機械を再起動します。

```bash
~/.local/bin/cafep-host uninstall
```

```bash
rm -rf ~/.local/share/cafep ~/.local/share/cafep-host ~/.local/state/cafep ~/.local/bin/cafep-host
```
