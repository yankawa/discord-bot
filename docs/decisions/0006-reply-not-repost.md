# ADR-0006: Utils Botは投稿を書き換えず、Bot自身の返信を操作する

- 状態: 採用（現行実装）
- 対象: Utils Bot
- 記録基準: リンク返信処理・Discord RESTアダプター

## 背景

利用者が投稿したURLを見やすくしたいが、投稿者の発言や所有権を変えるべきではない。元メッセージの削除とWebhookによる再投稿は、本人の編集、リアクション、返信関係を変えてしまう。

## 決定

元メッセージを保持し、補正URLはBot自身の返信として送信する。追跡中の元投稿が編集・削除された場合も、編集・削除するのはBotの返信だけとする。ユーザーやロールへの不要な通知を起こさないよう、メンションを無効化する。

## 比較した選択肢（設計上の比較）

| 選択肢 | 利点 | 問題 |
| --- | --- | --- |
| 元メッセージを削除しWebhook再投稿 | 一体化した見た目にできる | 投稿者の編集権・反応・返信履歴を変える |
| 元投稿の埋め込みを抑制してBotだけ表示 | 重複プレビューを抑えられる | 強い権限と追加操作が必要 |
| **Bot返信（採用）** | 投稿者の原文が残り、権限を絞れる | 元URLとBot返信の両方が表示される場合がある |

## 帰結・制約

DiscordとFxEmbedが生成する埋め込みの表示可否までは保証しない。元投稿の非表示・削除を引き受けないため、管理権限を増やす理由にはしない。返信の一時的な重複を防ぐためnonceと保存済み返信IDを利用するが、プロセスクラッシュを含む全条件下で厳密なexactly-once配信は保証しない。

**見直し条件**：ユーザーがプレビューの重複表示を重大な問題と判断したとき。その場合も原文保持と権限増加のトレードオフを先に評価する。

## 実装上の根拠と検証

- [`internal/links/controller.go`](../../internal/links/controller.go)：返信の作成・更新・削除
- [`internal/discordapi/links.go`](../../internal/discordapi/links.go)：`MessageReference`・`AllowedMentions`・nonce
- [`internal/links/controller_test.go`](../../internal/links/controller_test.go)、[`internal/discordapi/adapter_test.go`](../../internal/discordapi/adapter_test.go)
