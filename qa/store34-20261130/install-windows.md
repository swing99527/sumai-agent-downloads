# 住まいAgent — Windows公式ストア導入・短縮手順

2026-11-30の検証用手順。Windows 11 x64＋Codexデスクトップ＋公式Chrome拡張0.4.53.4。同じ固定rc8を使い、導入後のチャット引継ぎだけを明確にした候補です。初回5分の再試験は未完了。既存の案件やChromeを変更・削除しません。

## 1. 一度の処理で取得・照合・導入する

現在のプロジェクトで実行します。最初の依頼から実際の原生接続まで計時し、本人待ち・再試行・チャット引継ぎも含めます。計時だけのために会話ログを探索しません。Windowsの通常の実行承認経路を使い、ネットワークやLOCALAPPDATAのサンドボックス制限が返った場合は、同じ処理について必要な通常ユーザー実行を依頼します。保護機能や環境変数を変更しません。

以下は同梱Nodeを使うPowerShell手順です。追加のNode/npm、ソース取得、設定API調査は不要。展開先の直下に`INSTALL.md`と`install.mjs`があり、`package/`内は製品とNodeです。

```powershell
$ErrorActionPreference = 'Stop'
$project = (Get-Location).Path
if ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString() -ne 'X64') { throw 'Windows x64 required' }
$bundle = Join-Path $project ('work\sumai-install-' + [Guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $bundle -ErrorAction Stop | Out-Null
$archive = Join-Path $bundle 'sumai-agent.zip'
curl.exe --fail --location --silent --show-error --max-time 90 --output $archive 'https://github.com/swing99527/sumai-agent-downloads/releases/download/qa-rental-29-rc8-20261127/sumai-agent-29-rental-rc8-win-x64.zip'
if ($LASTEXITCODE -ne 0) { throw 'Download failed; preserve the actual error' }
if ((Get-Item -LiteralPath $archive).Length -ne 35355533 -or (Get-FileHash -LiteralPath $archive -Algorithm SHA256).Hash -ne 'b8d61b9ee1507ecbe4d65321989245d168d86ef128741487c4a41723bec46008') { throw 'Archive identity mismatch' }
tar.exe -xf $archive -C $bundle
if ($LASTEXITCODE -ne 0) { throw 'Archive extraction failed' }
& (Join-Path $bundle 'package\runtime\node.exe') (Join-Path $bundle 'install.mjs') $project Codex --prepare-browser
if ($LASTEXITCODE -ne 0) { throw 'Installer failed; inspect its returned reason' }
```

ソースは`14e23dd9ee7c8e33c6294f627aa96ea8ae42d741`。取得したZIPのSHAとサイズが違う場合は停止します。通信失敗を版の不一致と混同せず、実際のエラーを処理します。インストーラーが既存製品との衝突を返した場合も上書きせず、同梱`INSTALL.md`の保全・更新手順を確認します。

## 2. 必要な本人確認を一度に伝える

インストーラーの結果に基づき、利用者の言語で必要な確認だけを同じ案内にまとめます。

- `project_trust_required`なら、今回の正確なプロジェクトだけを信頼しローカルMCPを実行してよいか本人へ確認。承認後は返された`approvedTrustCommand`のcommand/argsを一度実行します。他プロジェクトの信頼を広げません。
- `browserPreparation.extension=store_opened`なら、今開いた専用Chromeで公式ストアの「Chromeに追加」と最終権限確認を本人に依頼します。拡張IDは`hoadgoaopafcjbgabnlbannhnfoghbld`。開発者モード、フォルダー選択、Googleへのログインは不要です。既に追加済みなら繰り返しません。

本人承認後に`configuration_effective`が返ったら、次へ進みます。新しい信頼確認やインストールを繰り返しません。

## 3. 原生ツールがなければ、同じプロジェクトへ一度だけ接続用チャットを引き継ぐ

現在の会話に`sumai.connection_status`が実際にあるなら、直接手順4へ。ない場合、利用可能な宿主ツールに原生MCP再読込が明示されていれば一度だけ使えます。それがなければ、**同じプロジェクトの接続用チャットへ直ちに一度引き継ぎます**。Codexデスクトップが`fork_thread`を提供している場合は`environment: {type: "same-directory"}`を指定し、返された子チャットへ`send_message_to_thread`で次だけを渡します。

> この同じプロジェクトには住まいAgent rc8を導入済み。今回のパスへの本人信頼と公式拡張の追加は承認済み（実際に得た範囲だけを記載）。開始時刻は引き継ぐ。現在の原生sumai.connection_statusを呼び、未接続ならconnect_browserを一度、その後connection_statusを確認する。再導入・再承認・別チャットの作成・REINS検索はしない。

この導入委託は上記の同プロジェクト引継ぎを含みます。返されたチャットIDを使い、推測した別プロジェクトへ進めません。宿主にこの手段がない場合のみ、その具体的な制約と必要な一操作を伝えます。**MCPの読込のために全体のapp-server daemonを調査・起動・再起動しません。** Computer UseでCodexの設定を操作したり、独自MCP試験スクリプトで原生接続を代替したりしません。

## 4. 接続を実確認して、その会話を利用開始の入口にする

同じ接続用会話の原生`sumai.connection_status`を呼び、未接続なら`sumai.connect_browser({})`を一度、続けて`connection_status`を呼びます。本人の拡張追加が待機期限を過ぎた場合のみ、追加完了後もう一度接続します。存在しないボタンは探させません。

`connected=true`、`ready=true`、`rentalSearchSupported=true`、`extensionVersion=0.4.53.4`を全部確認して終了時刻を記録。300秒を超えたら、実接続が成功しても五分目標は未達です。修復や引継ぎで開始時刻を変えません。

成功した会話で「準備できました。この会話にお客様の希望をそのまま送ってください」と案内します。自然文、または`$sumai`＋希望で始められます。元の導入会話には実際の利用開始チャットのリンクか正確なタイトルだけを示し、利用者に引継ぎ作業をさせません。

REINSのログインと本人の規程確認は業務の初回に別途必要です。接続だけの試験では検索しません。パスワード、Cookie、トークンは読取・保存・出力しません。案件・原図・旧製品を削除しません。
