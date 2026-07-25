# ステークホルダー・ジオラマ ― ４次元トンボのメガネ

ひとつのテーマを、関係者みんなの視点から眺める対話ツール。
経済・環境・社会 × 短期・中期・長期のレンズで、誰が得して誰が損するかを見える化します。

- 単一HTML・依存なし（フォントのみ Google Fonts）
- 3つのモード（ひとりで使う／ファシリテーターとして配信／参加者として見る）
- 結果は Markdown でコピーして持ち出せます

公開URL: https://kizukikumitate-stack.github.io/stakeholder-diorama/

## モード

| モード | 保存先 | できること |
|---|---|---|
| ひとりで使う | ブラウザの localStorage のみ（サーバー送信なし） | すべて編集可 |
| ファシリテーターとして配信 | localStorage ＋ 合言葉の部屋に配信 | すべて編集可。編集は約0.7秒後に配信される |
| 参加者として見る | 保存しない（受信専用） | 3.5秒ごとに受信。観点・時間軸のレンズと フィールド／一覧表 の切り替えは自由 |

配信した盤面は48時間で自動削除されます。合言葉を知っている人は誰でも閲覧できるため、
実名や社外秘の情報は入力しないでください。

## サーバー側（きづきくみたての Vercel に同居）

ブラウザだけでは共有ストアと AI 呼び出しができないため、
`democracy-fitness-survey`（https://democracy-fitness-survey.vercel.app）に API を置いています。
妖怪ワークショップ（`/api/yokai-room` `/api/yokai-claude`）と同じ構成です。

| エンドポイント | 役割 |
|---|---|
| `POST /api/diorama-room` | ライブ配信の共有ストア。`action: saveRoom / getRoom`。Supabase `diorama_rooms` テーブル（service_role 経由・RLSは有効化のみ） |
| `POST /api/diorama-ai` | 「AIで下ごしらえ」の中継。フロントからは `business` の一文だけ渡し、プロンプトと `ANTHROPIC_API_KEY` はサーバー側に置く |

### セットアップ（初回のみ）

1. Supabase SQL Editor で `democracy-fitness-survey/supabase/create_diorama_rooms.sql` を実行
2. Vercel の環境変数を確認（`ANTHROPIC_API_KEY` は妖怪ワークショップと共用。
   モデルを変えたいときだけ `DIORAMA_CLAUDE_MODEL` を追加。既定は `claude-opus-5`）
3. `democracy-fitness-survey` をデプロイ

CORS の許可オリジンは各ルートの `ALLOWED_ORIGINS` にあります（GitHub Pages とローカル確認用）。

## ローカルで動かす

```bash
python3 -m http.server 8099
```

http://localhost:8099 を開く（このオリジンは API 側でも許可済み）。
