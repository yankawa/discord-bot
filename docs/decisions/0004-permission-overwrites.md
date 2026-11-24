# ADR-0004: 管理権限だけを変更し、作成者へ権限管理を委譲しない

- 状態: 採用（現行実装）
- 対象: Times Bot
- 記録基準: 権限上書きポリシー

## 背景

Discordの権限上書きには `@everyone`、ロール、メンバー個別の許可・拒否がある。作成者だけに管理機能を残すには、`@everyone` の設定だけでなく、既存のロールや個別許可も考慮する必要がある。一方、閲覧・投稿などの無関係な権限を壊したくない。

## 決定

- 管理対象の上書きから、原則として `Manage Channels` と `Manage Roles` の許可を取り除き、拒否を設定する。
- 作成者の個別上書きでは `Manage Channels` を許可するが、`Manage Roles` は拒否する。
- Bot自身には管理と権限更新に必要な許可を残す。作成者・Botには `View Channel`、音声系なら `Connect` も確保する。
- それ以外の権限ビットを保持し、Discord APIへは `permission_overwrites` のみを更新する。

## 比較した選択肢（設計上の比較）

| 選択肢 | 利点 | 問題 |
| --- | --- | --- |
| `@everyone` だけ拒否 | 変更が少ない | 他のロールや個別の管理許可による例外が残り得る |
| 全上書きの作り直し | 単純な完成状態を作りやすい | 閲覧・送信など無関係な権限を失わせる |
| **管理関連ビットのみ整理（採用）** | 目的の管理権限を制御しつつ他設定を保持 | 個別上書きが増え、カテゴリーとの権限同期から外れる |

## 帰結・限界

作成者はチャンネルの管理ができるが、任意の相手へ権限を再配布する自由は持たない。Guild所有者・Administrator権限者による操作は制限できない。カテゴリーの権限変更は子チャンネルへ自動同期されない場合があるため、定期再照合の対象・運用手順を維持する必要がある。

**見直し条件**：チャンネルごとに複数管理者を認める、作成者に権限編集まで委ねるなど、所有権モデルが変わる場合。

## 実装上の根拠と検証

- [`internal/owner/policy.go`](../../internal/owner/policy.go)：`BuildOverwrites`
- [`internal/discordapi/owner.go`](../../internal/discordapi/owner.go)：権限上書きのREST更新
- [`internal/owner/policy_test.go`](../../internal/owner/policy_test.go)、[`internal/discordapi/adapter_test.go`](../../internal/discordapi/adapter_test.go)
