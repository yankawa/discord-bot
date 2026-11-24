# 開発・公開リポジトリの運用

## リポジトリの役割

- 開発用（Private）: https://github.com/astrapath-dev/discord-bot
- 公開用（Public）: https://github.com/yankawa/discord-bot

開発、Issue・Pull Requestのレビュー、テスト、CIは開発用リポジトリを主な作業場所とします。公開用リポジトリにはレビュー済みのソースコード・ドキュメント・リリースのみを反映します。

## 公開フロー

1. 開発用リポジトリで変更を作成し、CIとレビューを完了します。
2. 差分を確認し、秘密情報、実サーバーのデータ、テスト認証情報、内部URL、公開しないIssueや文書が含まれないことを確認します。
3. 公開対象の**ファイル内容**を公開用リポジトリに反映します。PrivateリポジトリのGit履歴をそのまま公開側へ転送しないでください。
4. 公開用リポジトリでCIとライセンス表記を確認します。
5. 公開用リポジトリにリリースタグを作成します。Releaseワークフローは公開用リポジトリでのみ動作します。

自動ミラーリングや公開側への自動pushは設定していません。公開リポジトリへは意図して選択した変更のみを反映してください。

## バージョン管理

`go.mod` のmodule宣言は現在 `github.com/astrapath-dev/discord-bot` です。公開用のGoモジュールとして外部から `go install` や `go get` する運用に移る場合は、公開リポジトリのパスとの整合性を確認してください。

## CIと配布

- 開発用リポジトリ: `.github/workflows/ci.yml` でテスト・ビルドを検証します。
- 開発用リポジトリ: `.github/workflows/security-scan.yml` でGoの依存関係と脆弱性を確認します。
- 公開用リポジトリ: `.github/workflows/release.yml` でタグから配布物を作成します。

GitHub ActionsのArtifactsはワークフローの実行結果です。公開用の正式なダウンロードはPublicリポジトリのReleasesを参照してください。
