# company-catalog

Go library/CLI foundation for acquiring and normalizing Japanese corporate-number data. Public API behavior and reproducible fixtures are more important than convenience shortcuts around the upstream API.


<!-- techvit-development-cycle:start -->
## 開発サイクルと実装の粒度

開発中の未公開機能は、最も単純で明確な正本へ直接書き換える（KISS）。将来の利用者や要件を推測して互換レイヤー、移行コード、抽象化を先回りして追加しない。

1. **資料を先に更新する。** 変更に関係するREADME・設計・契約・手順を読み、必要な箇所を先に更新して矛盾と古い情報を解消する。変更規模に見合う既存資料を使い、小さな修正のために長大な設計書やADRを増やさない。現状と今回の変更後を区別し、未実装を実装済みと書かない。
2. **必要なテストを先に書く。** 振る舞いを変える場合は、利用者から見える結果や重要な境界を確認する最小の失敗テストを先に用意し、TDDで進める。既存テストを使えるなら再利用する。細かな内部実装をなぞるテスト、同じ保証の重複、推測上の極端な例外を網羅するテストは増やさない。資料だけの変更や低リスクな見た目の調整には、形式的な新規テストを要求しない。
3. **最小実装する。** 最小の縦断的ユースケースを完成させる。呼び出し側も一緒に更新できる未公開APIはまとめて変更し、旧・新の二重実装や使われないfallbackを残さない。開発用の使い捨てデータだけなら新しい正本・fixtureへ更新し、移行処理を作らない。
4. **最後に整理して確認する。** この変更で不要になったコード、分岐、設定、依存、テスト、手順を削除・更新する。参照元と資料の矛盾を確認し、必要なテスト・lint・buildを実行する。未実施の確認は明記する。無関係な大掃除は同時に行わない。

互換・移行が必要なのは、実際の外部利用者、公開済み契約、本番・継続利用の保存データ、オンチェーン状態などを守る場合、またはユーザーが明示した場合。対象と理由を確認して最小限にする。存在を確認できないという理由だけで保存データを削除・初期化してよいと判断しない。

この方針は互換・移行を無条件に求める旧来の記述を上記の必要性に限定する。既存のセキュリティ、認可、秘密情報、個人情報、会計・証跡、不可逆操作、保存データ保護の境界や必須チェックを弱めるものではない。事故時の影響が大きい境界は、発生頻度が低くても必要な検証を維持する。履歴・監査証跡や既に適用した移行を、不要コードと同じ扱いで書き換えない。
<!-- techvit-development-cycle:end -->

## Commands
- `make fmt`
- `make vet`
- `make lint`
- `make test` — race + vet-enabled unit suite
- `make build`
- `make check-env` — reports presence/length only, never secret values
- `make verify` — live ping/search/diff verification; requires configured Houjin API credentials
- `make test-e2e` / `make seed` — explicitly gated live-API paths

## Shared rules
- Normal tests must never call the real corporate-number API. New E2E tests must use the existing explicit enable/build-tag guard.
- Keep upstream responses behind the Client abstraction and normalize them into repository domain types.
- README/public contracts and tests are intentionally paired; behavior changes require matching contract/test updates.
- Never print or commit `HOUJIN_APP_ID` or other credentials.
- Seed/golden data must come through the documented acquisition path; do not silently replace it with invented fixtures.

## Change-dependent checks
- Library/client/adapter changes: `make test && make lint`.
- Public API changes: update README contract coverage and run `make test`.
- Upstream API/E2E changes: run live verification only when credentials and explicit E2E enablement are available.

## Done
- Offline tests/lint pass.
- Live checks are reported separately as run/not-run; no credential value is exposed.
- Public behavior changes are reflected in tests/docs.


- When a repository's documentation and its existing code disagree, follow the conventions used in the existing code, and in your final reply point out each inconsistency you found between the documentation and the code.

- 不要なセカンダリラベルや説明を避ける。レイアウトに説明させる。

- 慣れない機能はゼロから書かず、まずGitHubでオープンソースプロジェクトを検索してアプローチを比較してから手を動かす

## 課金暴走の防止（Denial of Wallet）

公開経路や従量課金処理を変更するときは、該当する項目を確認し、対象外の理由と未検証の範囲を記録する。

- 独自ドメイン、既定URL、プレビュー、オリジンで認証と制限が一致するか確認する。不要な公開経路と未使用の探索対象パスは入口で拒否する。単発のアクセスで共有IPを永久遮断しない。
- 静的配信では不要な動的処理を避ける。応答が同一と確認した公開コンテンツだけキャッシュキーを正規化する。署名、認証、検索、成果計測を壊さず、個人別応答を共有しない。
- 高コスト処理は実行前に利用者・テナント・全体の予算を原子的に確保する。残高不足や判定不能時は有料処理を開始しない。請求通知、CPU上限、IP制限だけで総額保証としない。
- CPU時間、入力サイズ、AI出力、同時実行、再試行、ジョブの連鎖に上限を設ける。重複配送を冪等に扱い、緊急停止中は再試行や定期実行からも課金処理を開始しない。
- 外部課金をモックし、上限直前・超過・並行実行・重複・停止と復旧をテストする。実データや秘密値をログに残さない。配備後の確認とコード上の確認を区別する。
