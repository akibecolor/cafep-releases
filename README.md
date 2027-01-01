# cafep

cafep は、Claude Code・ターミナル・エディタ・Git・ブラウザを「列」に並べて使うデスクトップアプリです(Windows・macOS。
Linux は試し版)。作業ごとに列を 1 つ作り、いくつもの作業を横に並べて進めます。列は手元の PC でも、ssh でつないだ別の機械でも動きます。

このリポジトリは配布用です。ソースコードはここにはありません。cafep は Anthropic の公式の製品ではありません。Claude と
Claude Code は Anthropic の製品です。

![cafep の画面。3 つの列が並び、左の列で Claude がコマンドの実行の許可を求めている](docs/images/overview.png)

## できること

- **作業を並べる**: 1 つの列に、Claude のチャット・ターミナル・Git・ファイルとエディタ・ブラウザがまとまっています
- **Claude に頼む**: 会話・許可・質問への答え・変更の確かめを、画面のボタンでできます。許可を待っている列は、左の一覧とベルで分かります
- **閉じても続く**: 列は「ホスト」という裏方のプログラムが動かします。cafep の窓を閉じても、Claude とターミナルは動き続けます
- **別の機械で動かす**: ssh や Tailscale でつないだ Linux(GPU のサーバ・WSL など)・Windows・Mac でも列を動かせます
- **アカウントを分ける**: 仕事用と個人用など、列ごとに使う Claude・GitHub・Google Drive・Slack のアカウントを選べます

## 入れ方

**Release のファイルを手で落とす必要はありません。** 下のコマンドが、その PC に合うものを選んで落とし、署名を確かめてから
入れます。画面と、列を動かすホストは 1 つにまとまっています。GitHub のアカウントも要りません。

始める前に、次の 3 つを確かめてください。

- **OS**: Windows 10 / 11(x64・ARM64)か、macOS 13(Ventura)以降の Apple シリコンの Mac(M1 以降)。Intel の Mac の版はありません。
  Linux(x64)は [試し版](#linux試し版) があります
- **Git**: 入っていなければ入れます。Windows は PowerShell で `winget install --id Git.Git -e --source winget`、Mac はターミナルで
  `xcode-select --install`、Linux はその OS の入れ方で
- **Claude の契約**: Claude Code を使える Claude のアカウント。料金は Anthropic との契約によります。
  Claude Code を別に入れておく必要はありません(cafep の画面のボタンで入ります)

### Windows

1. スタートメニューで「PowerShell」を探して開きます。管理者として開く必要はありません。
2. 次の 2 行を、1 行ずつ貼り付けて Enter を押します。1 行目で入れるためのスクリプトを落とし、2 行目で動かします。

   ```powershell
   [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072; $ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -UseBasicParsing https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.ps1 -OutFile $env:TEMP\update-cafep.ps1
   ```

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\update-cafep.ps1
   ```

3. 「署名を確かめました」「SHA-256 を確かめました」と進み、「更新しました」と出れば終わりです。初めて入れるときも「更新」と出ます。
   - SmartScreen の警告が出たら、「詳細情報」→「実行」で進めます(Windows の版には、まだ OS の署名がありません)
4. cafep が自動で起動します。窓が開けば成功です。次からは、デスクトップかスタートメニューの「cafep」で開きます。

入る場所は `%LOCALAPPDATA%\cafep\app` です。デスクトップに「cafep」、スタートメニューの「cafep」のフォルダに「cafep」と
「cafep を更新」ができます。

### macOS

1. 「ターミナル」を開きます(⌘ + スペースを押して「ターミナル」と打つと出ます)。
2. 次の 1 行を貼り付けて Enter を押します。

   ```bash
   curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.sh -o "$TMPDIR/update-cafep.sh" && /bin/bash "$TMPDIR/update-cafep.sh"
   ```

3. 「署名を確かめました」「SHA-256 を確かめました」と進み、「更新しました」と出れば終わりです。初めて入れるときも「更新」と出ます。
4. cafep が自動で起動します。窓が開けば成功です。次からは、ホームの「アプリケーション」フォルダの `cafep.app` で開きます。

入る場所は `~/Applications/cafep` です。`~/Applications` に `cafep.app`、`~/Applications/cafep` に「cafep を更新.command」ができます。

### Linux(試し版)

x64 の Linux で使える、試し版です。まだ Nightly だけで、Stable にはありません。

1. ターミナルを開きます。SteamOS では、デスクトップモードで開きます。
2. 次の 1 行を貼り付けて Enter を押します。管理者の権限は要りません。

   ```bash
   curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep-linux.sh | bash
   ```

3. 「署名を確かめました」「SHA-256 を確かめました」と進み、「入れました」と出れば終わりです。
4. アプリの一覧の「cafep」から起動します。

入る場所は `~/.local/share/cafep-app` です。新しい版は、下の「更新」のとおりアプリの中から入れられます。
1.0.567 までの版だけは、同じ 1 行をもう一度動かして、cafep を閉じて開き直します。消し方は [Linux の画面](docs/faq.md#linux-の画面試し版) にあります。

### 起動したら

1. 「この PC のホストを入れる」を押します。1 台の PC だけで使うときも要ります。
2. 「Claude CLI を入れる」が出たら押します。cafep が使う版の Claude Code が入ります(300 MB ほど)。
3. 設定の「ホスト・アカウント」の「アカウントを追加」で、Claude にログインします。
4. 「新しい列」で作業するフォルダを選ぶと、チャットやターミナルが使えます。

画面を見ながら進めるときは [最初の 5 分](docs/getting-started.md) をどうぞ。

### Stable と Nightly

何も付けなければ、落ち着いた版の **Stable** が入ります。毎日の開発中の版(**Nightly**)を使うときは、Windows は 2 行目、macOS は
1 行の最後に ` -Channel nightly` を足します。後から設定の「アップデート」の「受け取る版」でも替えられます。Linux は、今は
Nightly だけです。

## 使い方

| ページ                                      | 中身                                                                      |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| [最初の 5 分](docs/getting-started.md)      | ホストを入れる・Claude にログインする・最初の列・許可に答える・変更を見る |
| [使い方](docs/guide.md)                     | 列・チャット・ターミナル・ファイル・Git・ブラウザ・複数のアカウント・キー |
| [別の機械で動かす](docs/hosts.md)           | ssh / Tailscale / WSL の先の機械をホストにする                            |
| [困ったとき・よくある質問](docs/faq.md)     | 入らない・つながらない・更新できない・ログの場所・消し方・料金            |
| [資格情報と安全](docs/security.md)          | 資格情報の置き場所・外へ送るもの・問題の知らせ方                          |
| [版と Release のファイル](docs/releases.md) | Stable と Nightly・ファイルの役目・署名の確かめ方                         |

## 更新と消し方

- **更新**: 新しい版が出ると、窓の上のほうに知らせが出ます。「更新する」を押すと、cafep が閉じて新しい版で開き直します。初めは、
  PC の操作が 10 分無いときに自動でも更新します(設定の「アップデート」で切れます)。列と実行中の Claude は止まりません。
  詳しくは [更新する](docs/guide.md#更新する)
- **消し方**: 手順は [cafep を消す](docs/faq.md#cafep-を消す)

## 不具合の知らせ

[Issues](https://github.com/akibecolor/cafep-releases/issues/new/choose) に書いてください。cafep の版(設定の「アップデート」の
「いまの版」)、OS とその版、起きたことと手順を添えてください。Issues は誰でも読めます。トークン・パスワードなどの秘密は
書かないでください。安全に関わる問題は [問題の知らせ方](docs/security.md#安全に関わる問題の知らせ方) を見てください。

## 利用の条件

今は無料で使えます(個人・法人とも。商用の作業にも)。ほかの人へ配ったり売ったりすることはできません。将来、つなぐホストの数・
同時に動かす列の数などに応じた有償の条件を設けることがあり、そのときは少なくとも 30 日前に知らせます。保証はありません。
全文は [LICENSE.md](LICENSE.md) を見てください。Claude Code などの外のサービスは、それぞれの提供元の条件に従います。

---

## English

cafep is a desktop app for Windows and macOS (Linux: preview) that puts Claude Code, terminals, an editor, Git and a browser side by side in
columns, one column per task. Columns run on this PC or on another machine over ssh or Tailscale (a GPU server, WSL, ...) and
keep running when you close the window. Each column can use its own accounts. The app's UI and these guides are in Japanese.
This repository only hosts releases; the source code is not here. cafep is not an official Anthropic product. Claude and Claude Code are products of Anthropic.

**Requirements**: Windows 10 / 11 (x64 or ARM64), or macOS 13 or later on Apple silicon (no Intel build), or x64 Linux (preview); Git; and a Claude
account that can use Claude Code. You do not need to install Claude Code yourself, download any release file by hand, or have
a GitHub account.

**Windows**: open PowerShell (not as administrator) and run these two lines, one at a time.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072; $ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -UseBasicParsing https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.ps1 -OutFile $env:TEMP\update-cafep.ps1
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\update-cafep.ps1
```

If SmartScreen warns you, choose "More info" > "Run anyway" (the Windows build has no OS code signature yet). cafep starts
when it is done; next time, open "cafep" from the desktop or the Start menu. It is installed in `%LOCALAPPDATA%\cafep\app`.

**macOS**: open Terminal and run this line.

```bash
curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep.sh -o "$TMPDIR/update-cafep.sh" && /bin/bash "$TMPDIR/update-cafep.sh"
```

cafep starts when it is done; next time, open `~/Applications/cafep.app`. It is installed in `~/Applications/cafep`.

**Linux (preview, x64)**: open a terminal and run this line. No root access is needed. On SteamOS, use
desktop mode.

```bash
curl -fsSL https://github.com/akibecolor/cafep-releases/releases/latest/download/update-cafep-linux.sh | bash
```

Then open "cafep" from your app launcher. It is installed in `~/.local/share/cafep-app`. Only Nightly is available for now.
To update from 1.0.567 or earlier, run the same line again and restart cafep; later versions update from inside the app.

**First start**: click "この PC のホストを入れる" (install the host on this PC), then "Claude CLI を入れる" (install Claude Code) if
it is shown, add your Claude account in Settings > "ホスト・アカウント" (hosts and accounts), and create a column with "新しい列"
(new column).

**Stable and Nightly**: you get Stable by default. For the daily development build, add ` -Channel nightly` to the end of the
second line (Windows) or of the line (macOS), or switch later in Settings > "アップデート" (update).

**Bug reports**: open an [issue](https://github.com/akibecolor/cafep-releases/issues/new/choose) with the cafep version, your OS and what
happened. Do not include secrets.

**Terms**: free to use for now, including commercial work; no redistribution; paid terms may be introduced later with at least
30 days' notice; no warranty. See [LICENSE.md](LICENSE.md).
