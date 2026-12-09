# マイナス状況管理

鶴橋風月のブロックごとに、シフトのマイナス（A・P）、ヘルプ、来てくれる人、公休を日別に共有するWebアプリ。

- 公開URL：https://genkiyurinariaemasora-crypto.github.io/minus-jokyo-app/
  - 井村ブロック専用：`?b=imura`
  - 藤原ブロック専用：`?b=fujiwara`
- 本体：`index.html`（1ファイル）。ブロックと店舗は `BLOCKS` に書く
- データ：Firebase Realtime Database（プロジェクト minus-jokyo）
- ルール：`database.rules.json` を Firebase コンソールの Realtime Database →「ルール」に貼り付け
- 公開：GitHub Pages（main に入ると1〜2分で自動反映）
