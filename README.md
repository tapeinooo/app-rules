# app-rules

自分用の Android アプリ・ウィジェットの共通ルールと、共通の部品。

- [RULES.md](RULES.md)：ルール本体
- `templates/build.yml`：GitHub Actions（ビルド・自動リリース）
- `templates/Updater.kt`・`templates/UpdateUi.kt`：アプリの中の更新
- `templates/proguard-rules.pro`：縮小（R8）の設定
- `templates/CLAUDE.md`：各アプリに置く CLAUDE.md のひな形

各アプリの CLAUDE.md にこのリポジトリへのリンクを書いておくと、Claude Code はそのアプリでもこのルールに従って作る。
