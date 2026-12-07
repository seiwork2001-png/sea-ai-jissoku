# sea-ai-jissoku

YouTubeチャンネル「シーのAI仕事実測」の共有フォルダ。Muse（あんこ）とClaude Code（PC）のファイル同期用リポジトリ（非公開）。

## 構成
- `CLAUDE.md` … プロジェクト指示書・役割分担（正本はMuse側）
- `context/` … Muse → Claude Code の参照資料（Claude Code側は読み取り専用）
- `output/` … Claude Code → Muse の成果物。ファイル名は `YYYY-MM-DD-<タスク名>.md`、冒頭に調査日・対象期間・出典を書く
- `snapshots/` … 変更検知用の前回データ

## ルール
- 企画・台本の正本はMuse側が管理する。Claude Codeは正本を変更せず、提案は別ファイルで出す
- 公開・送信・削除はしない。外部操作は本人の承認が必要
- 数値には出典・確認日・対象期間を付ける。取得できない項目は「未確認」と書く
