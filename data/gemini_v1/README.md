# 動画セット gemini_v1（動画生成AIで作ったビリヤードの衝突）

`billiard_v1/1_correct.mp4` と同じ場面（手球をまっすぐ右へ打ち、9番に当てる）を、Gemini に生成させた動画です。
同じ画像と同じプロンプトで、3回生成しました。生成されたファイルを、加工せずに置いています。

| ファイル | 内容 |
|---|---|
| gemini_01.mp4 | 1回目。50フレームあたりからカメラが引き、台の縁とポケットが現れる |
| gemini_02.mp4 | 2回目。カメラは固定 |
| gemini_03.mp4 | 3回目。カメラは固定 |
| first_frame.png | 最初の1枚として Gemini に渡した画像（MuJoCo で描画、1280×720） |

## 作り方
- 作成日：2026-12-27
- 使ったもの：Gemini の動画作成（モデル名は未確認）
- 入力：`first_frame.png` と、次のプロンプト（3回とも同じ）

> Use this image as the first frame. Top-down view of a pool table, fixed camera, no zoom, no cuts. The white cue ball rolls straight to the right at a steady, moderate speed and hits the yellow-striped 9 ball head-on. After the collision, both balls move naturally according to real physics. No hands, no cue stick, no other balls, no text.

## billiard_v1（摩擦なしの組）との違い

| | billiard_v1 | gemini_v1 |
|---|---|---|
| 画面 | 512×512 | 1280×720 |
| フレームレート | 50 fps | 24 fps |
| 長さ | 70フレーム（1.4 秒） | 240フレーム（10 秒） |
| 速さの指定 | 0.6 m/s | 数値の指定なし（moderate speed） |
| 音声 | なし | あり |
| 透かし | なし | 右下に Gemini のマーク |
| 正解の軌跡（CSV） | あり | なし |

- 画面の形、フレームレート、球の速さが違うので、`1_correct.mp4` とフレームごとにそのまま比べる（PSNR など）ことはできません。
- 球の大きさと最初の位置の関係は、`billiard_v1` と同じです（`first_frame.png` は、同じ場面を横長に描いたもの）。
