# tabi-no-yotei（みんなの予定表）

スマホで使える、共有できるシンプルな予定表です。1ファイル（`index.html`）で、claude.ai の Artifact として公開して使います。

- 公開ページ: https://claude.ai/artifact/HzF1GYaQdrpV4KzRudtNmR
- ログイン（claude.ai アカウント）したユーザーが閲覧・編集できます
- 月曜始まりの月表示、日付タップでその日の予定一覧
- 複数日にわたる予定、終日予定
- 予定ごとに「みんなと共有」／「自分だけ」を選択
- メモ内の `https://` リンクはタップで開けます

## データ

予定は Artifact の `db` 機能に保存されます。

- 共有の予定: `events/<id>`
- 自分だけの予定: `data/users/<userId>/<id>`（本人のみ閲覧可）

各予定のフィールド: `title`, `date`, `endDate`, `allDay`, `start`, `end`, `note`, `done`, `by`, `updated`

ページには `db` と `user`（scope: `profile`）の capability 宣言が必要です。
