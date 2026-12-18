<p align="center"><img src="assets/Ferv.png" alt="" width="108"></p>
<h1 align="center">Ferv</h1>
<p align="center">AI と一対一で話す。必要になったら、その会話から並列開発へ。</p>
<p align="center"><strong><a href="https://github.com/kukkiiKUNN/Ferv/releases/latest/download/Ferv.dmg">Mac 版をダウンロード（DMG）</a></strong>　·　<a href="https://github.com/kukkiiKUNN/Ferv/releases/latest">リリースノート</a></p>

![Ferv の新しいチャット画面](assets/chat.png)

## Ferv でできること

- **個別チャット**　Claude Code、Codex、Gemini CLI、OpenCode を切り替えられます。開発に引き継ぐメッセージも自分で選べます。
- **並列開発**　担当ごとに Git worktree を用意し、変更を比較して必要な差分を取り込めます。
- **接続の切り替え**　対応する CLI の既存ログインを利用できます。API キーも複数登録でき、キーは Mac のキーチェーンに保存します。

## インストール

1. [Ferv.dmg](https://github.com/kukkiiKUNN/Ferv/releases/latest/download/Ferv.dmg) を開きます。
2. 左の **Ferv** を右の **アプリケーション** フォルダへドラッグします。旧版が開いていたら先に終了してください。
3. ディスクを取り出し、アプリケーションフォルダから Ferv を開きます。

Mac 用のユニバーサルアプリです。Apple Silicon と Intel の両方の実行ファイルを含みます。ビルド設定の最低バージョンは macOS 11 です。各 CLI には別途動作条件があります。

**初回起動時の注意**　この配布版はアドホック署名で、Apple の Developer ID 署名・公証はありません。警告が出た場合は配布元と [リリースの SHA256SUMS.txt](https://github.com/kukkiiKUNN/Ferv/releases/latest/download/SHA256SUMS.txt) を確認し、[Apple の案内](https://support.apple.com/ja-jp/guide/mac-help/mh40616/mac) をお読みください。

## はじめに

Node.js と npx、利用する CLI を用意し、「アカウントと接続」から「CLI を診断」を開きます。並列開発には Git とコミット済みのリポジトリが必要です。

AI サービスの契約・利用料金は各社の条件によります。会話履歴は Mac 内に平文で保存されます。送信した内容は選んだ CLI と提供元が処理します。作業場所を分けてもファイルへのアクセス権は制限されません。コマンドの実行やファイル変更は承認前に確認してください。

## ログイン先を選ぶ

「アカウントと接続」を開くと、ログイン済みの接続には緑のチェックが付きます。メールアドレスとプランは CLI から取得できた場合だけ表示します。「保存済み」「認証情報あり」はログインの有効性が未確認です。

- **CLI に追従**　標準の CLI のログインを使います。公式アプリ側だけの変更や、識別情報が提供されない変更は検知できないことがあります。
- **固定する**　「プロファイル追加」から専用の設定でログインし、AI ごとに新規接続の既定値を選びます。
- **会話ごとに切り替える**　チャット上部の接続名を押して、プロファイルか API キーを選びます。切り替える前の会話は自動で引き継がれません。下書き・添付・共有資料は送信前に確認してください。

入力欄の左下にあるアイコンは、左から添付、テンプレート挿入、送信内容の確認です。カーソルを重ねると説明が表示されます。

## 更新とライセンス

起動時と「設定 → 更新を確認」で [最新版の情報](https://github.com/kukkiiKUNN/Ferv/releases/latest/download/latest.json) を取得します。更新は利用者の確認後にダウンロードし、Ferv の更新用署名を検証してからインストールします。再起動すると反映されます。旧開発版からは一度 DMG で入れ替えてください。

個人・仕事での利用は無料です。改造・再配布などの制限は [Ferv ライセンス](LICENSE.md) をご覧ください。第三者ライセンスはアプリの「設定 → ライセンス」から確認できます。
