# ADR-0003: 作成者の同定は監査ログを根拠とし、不明時は権限を閉じる

- 状態: 採用（現行実装）
- 対象: Times Bot
- 記録基準: `internal/owner` の同定・再照合処理

## 背景

チャンネル作成イベントに作成者IDが常に直接含まれるわけではない。作成直後に取得した最新の監査ログをそのまま採用すると、同時作成やログ到着遅延によって他人を管理者として扱う危険がある。

## 決定

`CHANNEL_CREATE` の監査ログについて、**対象IDが作成チャンネルIDと一致**し、実行者IDが有効である場合にのみ作成者を確定する。未確定なら一般利用者の `Manage Channels` と `Manage Roles` を拒否したまま再試行する。根拠を永続化してから作成者の管理権限を付与する。

## 比較した選択肢（設計上の比較）

| 選択肢 | 利点 | 問題 |
| --- | --- | --- |
| 直近の監査ログの実行者 | 実装が単純 | 同時作成時に取り違える |
| 作成を要求した利用者を推測 | 監査ログ待機が不要 | 標準作成操作では要求者を信頼できる形で得られない |
| **対象ID一致の監査ログ（採用）** | 所有権割当ての根拠を検証できる | 監査ログの遅延・取得失敗・検索上限を受ける |

## 帰結と見直し条件

作成者が不明な時間は、作成者本人も管理機能を使えないことがある。これは他人への誤った権限付与を避けるための意図的な制約であり、Botは再照合・警告ログによって復旧を試みる。監査ログが永続的に得られない場合の所有者の手動確定は現行機能に含めず、要件が生じたら認証・承認フローを別途設計する。

## 実装上の根拠と検証

- [`internal/owner/audit.go`](../../internal/owner/audit.go)：`FindCreateEntry`、`LookupCreateEntry`
- [`internal/owner/controller.go`](../../internal/owner/controller.go)：`assignEvidence`、`reconcile`
- [`internal/owner/audit_test.go`](../../internal/owner/audit_test.go)、[`internal/owner/controller_test.go`](../../internal/owner/controller_test.go)
