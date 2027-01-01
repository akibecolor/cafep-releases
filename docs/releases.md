# 版と Release のファイル

入れる・更新するだけなら、このページを読む必要はありません。[入れ方](../README.md#入れ方) のコマンドが、要るものを選んで落とし、
確かめてから入れます。

## Stable と Nightly

- **Stable**: Nightly のうち、使って問題の無かった版を選んで出す落ち着いた版です。タグは `stable-<版>`
- **Nightly**: 毎日自動で作る開発中の版です。自動の試験を通ったものだけが出ます。タグは `nightly-<版>`。試している機能が
  あるときは、設定の「試す機能」で 1 つずつ切れます

設定の「アップデート」の「受け取る版」で切り替えます。Nightly から Stable に切り替えても、いまより古い版には戻しません。Stable が
追いつくまで、いまの版のまま待ちます。

タグが `stable` と `nightly` だけの Release は、それぞれの最新の版を指す札です。更新のスクリプトが読みます。

## Release のファイル

| ファイル                                             | 中身                                                                                                          |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `cafep-win-x64.zip`・`cafep-win-arm64.zip`           | Windows の cafep(x64・ARM64)                                                                                  |
| `cafep-win-x64-app.zip`・`cafep-win-arm64-app.zip`   | 前の版から変わった所だけを入れて、更新を速くする部品                                                          |
| `cafep-mac-arm64.zip`                                | Mac の cafep(Apple シリコン)                                                                                  |
| `cafep-mac-arm64-app.zip`・`cafep-mac-arm64-app.txt` | 前の版から変わった所だけを入れて、更新を速くする部品と、その一覧                                              |
| `cafep-linux-x64.tar.gz`                             | Linux の cafep(x64。試し版。今は Nightly だけ)                                                                |
| `cafep-host-*.tar.gz`                                | OS ごとのホスト(列を動かすもの)。離れたホストが更新のときに自分で取ります                                     |
| `*.sha256`                                           | それぞれのファイルの SHA-256                                                                                  |
| `update-cafep.ps1`・`update-cafep.sh`                | 入れる・更新するスクリプト(Windows・Mac)                                                                      |
| `update-cafep-linux.sh`                              | 入れる・更新するスクリプト(Linux)                                                                             |
| `make-local-signing-cert.sh`                         | 署名の無い古い Mac の版で、更新のたびにキーチェーンのパスワードを聞かれるときに使うもの。今の版では要りません |
| `hostclient-win-x64.exe`・`hostclient-win-arm64.exe` | cafep の開発の試験に使う道具。使うときには要りません                                                          |
| `version.json`・`version.json.sig`                   | 版の情報(各ファイルの SHA-256 と受け取る版)と、その署名                                                       |

## 署名の確かめ方

更新のスクリプトは、入れる前に次を確かめます。1 つでも合わなければ入れず、いまの版のまま止まります。

1. `version.json` の署名(ed25519)が、スクリプトの中の公開鍵と合う
2. 選んだ受け取る版(Stable か Nightly)のものである
3. 札の期限(署名から 14 日)が過ぎていない。過ぎていれば、公開が止まっているか、古い版を出し続けられているおそれがあります
4. 落としたファイルの SHA-256 が、署名した `version.json` に書いた値と合う

- 公開鍵の ID は `3fa23c70674b5d23`、公開鍵は `P6I8cGdLXSMgpQXkfeaHu/JvfpjQ6aoZNEcLASemSY0=` です。スクリプトを動かすと
  「署名を確かめました(鍵 3fa23c70674b5d23)」と出ます
- 最初に落とす更新のスクリプトだけは、この署名では確かめていません。GitHub の HTTPS を信じて受け取ることになります

落としたファイルの SHA-256 を自分で見るときは、次を打ち、`version.json` か `*.sha256` の値と比べます。

```powershell
Get-FileHash -Algorithm SHA256 <ファイル>
```

```bash
shasum -a 256 <ファイル>
```

OS の署名: Mac の版は Developer ID で署名し、Apple の公証を通しています。Windows の版には、まだ Authenticode の署名がありません。
