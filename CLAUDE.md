# CLAUDE.md

koto house の開発ルールは AGENTS.md にすべて書いてあります。
作業前に必ず AGENTS.md を読み、そのルールに従ってください。

（Claude Code 向け補足）
- このリポジトリ（can4304880-gif/koto-house）の中だけで作業する。
- 作業前に backup-pre タグ、作業後に backup-post タグを作成・push する。
- JS/CSS を変えたら HTML の ?v= を必ず更新（キャッシュ対策）。
- 完了後は push まで実行し、GitHub Actions の成功を確認する。
