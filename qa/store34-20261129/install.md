# 住まいAgent — 公式ストア接続の固定候補（2026-11-29）

この手順はCodexに渡す導入委託です。現在のプロジェクトに、固定rc8と公式Chrome拡張0.4.53.4を導入してください。Windows 11 x64またはApple Silicon Macに対応します。正式ストア.4は公開済みですが、両環境の初回5分・更新試験は検証中です。未検証を成功と報告しません。

## 固定取得先

| OS | ファイル | bytes | SHA-256 |
|---|---|---:|---|
| Windows x64 | [ZIP](https://github.com/swing99527/sumai-agent-downloads/releases/download/qa-rental-29-rc8-20261127/sumai-agent-29-rental-rc8-win-x64.zip) | 35355533 | b8d61b9ee1507ecbe4d65321989245d168d86ef128741487c4a41723bec46008 |
| Apple Silicon Mac | [tar.gz](https://github.com/swing99527/sumai-agent-downloads/releases/download/qa-rental-29-rc8-20261127/sumai-agent-29-rental-rc8-darwin-arm64.tar.gz) | 39543422 | d3d421060438c823f1d080b387d2feb85a6bfdc8b81e9c4ebe2b798ce3724a08 |

ソース: 14e23dd9ee7c8e33c6294f627aa96ea8ae42d741。公式拡張ID: hoadgoaopafcjbgabnlbannhnfoghbld。
この版はREINSの売買中古マンションと統一賃貸検索を備えますが、入口の存在だけで全業務場面を検証済みとはしません。

## 初回導入

1. 委託メッセージの時刻を開始時刻として記録。OS/CPUと現在のプロジェクトだけ確認し、上の対応アーカイブを新しい作業用フォルダーへ取得、サイズ/SHAを照合、標準tarで展開します。Nodeは同梱、npm・Homebrew・開発ソースの取得は不要。アーカイブ内のINSTALL.mdを読んで進めます。既存案件・別プロジェクト・Chromeを消さないこと。
2. 同梱Nodeで `install.mjs PROJECT Codex --prepare-browser` を実行。PROJECTは現在の空プロジェクトの絶対パス。NodeはWindowsでは `package/runtime/node.exe`、Macでは `package/runtime/node`。Windowsでは最初から宿主の正式な通常ユーザー実行を利用し、LOCALAPPDATAを書換えません。これは依存の導入、専用Chromeと公式商店の準備を一括で行います。
3. インストーラーの公式診断が `project_trust_required` の時だけ、正確なPROJECTへの信頼を本人に確認。その承認後、同梱Nodeで `install.mjs PROJECT Codex --approve-project-trust` を一度実行します。すでに有効なら不要。他プロジェクトの信頼を変更しません。Chromeの公式商店で拡張の追加権限が必要なら本人に確認してもらいます。フォルダー選択、開発者モード、QA拡張のローカル読込は使用しません。
4. 現在の対話にsumaiがなければ宿主の公式な再読込を使い、必要な場合だけ同じプロジェクトの接続確認チャットへ一度引き継ぎます。この委託はその接続用引継ぎを含みます。引継ぐ内容はプロジェクト、導入済み、承認済み範囲、次の接続確認だけ。再インストールや独自スクリプトの作成は不要です。
5. 原生 `sumai.connection_status` を呼び、未接続なら `sumai.connect_browser({})` を一度実行。本人の拡張追加がツール待機期限を過ぎた場合のみ、完了後もう一度接続します。接続ページに存在しないボタンを探させません。同じ対話の原生応答で `connected=true`、`ready=true`、`rentalSearchSupported=true`、`extensionVersion=0.4.53.4` を実確認した時刻を接通時刻とします。Computer Useや別のMCPテストプログラムで原生接通を代替しません。

初回の総時間は委託から接通まで。ダウンロード・モデル処理・本人待ち・再試行を含め、300秒以下を合格とします。超過しても可能な処理を続け、元の開始時刻を保持します。新しい接続チャットや修復後に計時をリセットしません。REINSの本人ログインは接続時間と分けます。

`extension_rental_update_required`、`extension_version_unconfirmed`、`extension_connection_pending` は未完了です。返された実際の理由を処理し、旧版を再追加したり、REINSログインを要求したりしてごまかしません。権限・認証・セキュリティ保護を迂回しません。

## 接続後

実際に原生接続が完了した対話で「準備できました。この対話にお客様の希望をそのまま送ってください」と案内。日常は自然文、明示的には `$sumai` と希望を入力します。CodexでSkillを認識したことを確認してからスラッシュ選択も案内できます。
希望・検索許可がまだない場合、勝手にREINSを検索しません。REINSログイン・規程確認・認証コードは本人、既存の有効なログインは再利用します。パスワード・Cookie・トークンを読出し/保存/報告しません。

時刻、総秒数、本人介入、版号、原生応答の非機密部分は現在のプロジェクトの私有記録へ保存。顧客向け返答に内部情報を並べず、未完なら必要な次の一操作だけ示します。
