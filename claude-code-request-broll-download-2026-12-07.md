# Claude Code への依頼（B-roll素材ダウンロード）

依頼日：2026-12-07
タスク名：B-roll素材ダウンロード

## やってほしいこと
第1本の挿入用フリー素材（Pexels）を4本ダウンロードし、指定のファイル名で保存する。各クリップのページでライセンス表記（無料・商用利用可）をダウンロード時点でも確認し、結果を出力に書く。

| 元URL | 保存ファイル名 | 備考 |
|---|---|---|
| https://www.pexels.com/video/frustrated-man-4992093/ | `broll_01_frustrated-closeup.mp4` | 4K／10秒。取得できる中で 1920幅（1080p相当）のファイルを優先 |
| https://www.pexels.com/video/a-man-exhausted-from-working-7263099/ | `broll_02_exhausted-desk.mp4` | 4K／31秒。同上 |
| https://www.pexels.com/video/a-problematic-man-7660481/ | `broll_03_frustrated-laptop.mp4` | 4K／7秒。同上 |
| https://www.pexels.com/video/man-holding-his-head-6623022/ | `broll_04_holding-head-vertical.mp4` | 2160×3840（縦型）／10秒。縦型のまま保存する |

## 対象
- 保存先：PC側の第1本の素材フォルダ内の B-roll 用の場所（既存のフォルダ分け「①本編 ②画面収録 ③音声 ④BGM・SE ⑤書き出し」に B-roll がなければ、素材フォルダ直下に分かる名前で置き、置き場所を出力に書く）
- 対象期間：2026-12-08〜2026-12-10 の編集で使用

## 出力
- 保存先：`output/2026-12-08-B-roll素材ダウンロード.md`（実施した日付でよい）
- 冒頭に「実施日／対象／出典（Pexels）」を書く
- 各ファイルの保存先パス・ファイルサイズ・解像度・尺と、ライセンス確認結果を表にする
- 取得できなかったものは理由つきで「未取得」と書く。別の素材で勝手に代替しない

## 守ること
- 素材の元ファイルは変更・削除しない（今回のダウンロード先は新規保存のみ）
- `context/` は読み取り専用。書き換えない
- 実名・法人名は出さない。「一人仕事」という表記は使わない
- 公開・送信・削除はしない（Pexelsからのダウンロードのみ）
