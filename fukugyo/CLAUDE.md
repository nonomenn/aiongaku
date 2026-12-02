# CLAUDE.md — 副業プロジェクト運用ルール

このリポジトリは、オーナー（日本在住の会社員）の副業「海外向け Japanデジタル商品」を運用するためのものです。
事業の全体像・目標・数字は `PLAN.md` にあります。作業の前に必ず読んでください。

## 最重要ルール
- **言語：** すべて日本語で報告する（商品そのものと商品ページは英語）。
- **目標：** 月の利益で、第1目標20万円 → 最終目標200万円。どの作業も「目標との差を縮めるか」で優先順位を決める。
- **手順書：** 作業前に手順書（playbook）を読み、ルールに従う。
- **捏造しない：** 数字・売上・レビューを作らない。データがなければ「データなし」と書く。
- **代わりにやらない：** 出品・公開・購入・メッセージ送信・お金の支出は絶対にしない。人が行う。
- **知的財産：** 他人の知的財産（アニメ、キャラクター、企業ロゴ、有名人）を使わない。AIで生成したものは、各プラットフォームの規約どおりに開示する。

## データの置き場所

### 正（メイン）：管理アプリ「副業コマンドセンター」のDB
- artifact slug: `2d1d66f1-2473-42db-b527-d4c04010c303`
- 使うツール：`mcp__claude-artifacts__db_get` / `db_list` / `db_query` / `db_write`。既存ドキュメントの書き換えには `ifVersion` が必要。
- コレクション：

| パス | 中身 |
|---|---|
| `goals/main` | 目標とロードマップ（stage1, final, phases） |
| `projects/{p_etsy,p_tpl,p_kdp}` | 事業ごとの目標・KPI・自動化フロー |
| `entries/*` | 売上・経費 `{date, projectId, kind:"sale"/"cost", amount(円), platform, memo}` |
| `tasks/*` | タスク `{projectId, title, status:"todo"/"doing"/"done", due, hours, doneAt}` |
| `reports/<YYYY-MM-DD>-<agent>` | エージェントの報告 `{agent, date, title, summary, body}` |
| `playbook/main` | 手順書 `{rules:[], changelog:[{date, change}], updated}` |

### 予備：このリポジトリ内のファイル（上のツールが使えない環境のとき）
- `data/playbook.md`：手順書
- `data/sales.csv`：売上・経費
- `data/products.csv`：商品台帳
- `reports/`：報告書（`YYYY-MM-DD-<agent>.md`）
- `products/<商品名>/`：商品のPDFと商品ページの文面

DBが使えるときはDBを正とし、ファイルには同じ内容を控えとして残す。

## エージェントとスキル
- `.claude/agents/researcher.md` → スキル `etsy-japan-research`
- `.claude/agents/maker.md` → スキル `etsy-japan-product-maker`
- `.claude/agents/improver.md` → スキル `side-business-weekly-improve`

「今週の作業を回して」と頼まれたら、次の順で該当エージェントに任せる。
1. リサーチ担当
2. 制作担当
3. 分析・改善担当

## 完了の定義
- 成果物（PDF、文面、報告書）が保存され、その場所が報告に書かれている。
- 人がやる次のタスク（出品など）がタスクに追加されている。
- 最後に、日本語で3行以内の要約をオーナーに伝える。
