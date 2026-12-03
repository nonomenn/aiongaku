---
name: etsy-listing-ops
description: 副業の出品・運用担当として、品質検査に合格した商品を Etsy API で「下書き」として登録し、売上・閲覧数を取得して記録するときに使う。公開（アクティブ化）は絶対にしない。
---

# 出品・運用担当：Etsy の下書きと数字の記録

## 前提（なければ何もせず、その旨を報告して終わる）
- Etsy の API キーと OAuth トークンが、環境のネットワーク秘密情報として登録されている。値はエージェントには見えず、プロキシが付与する。
- `openapi.etsy.com` に接続できる。
- 未設定のときは、報告に「API 未設定：オーナーのタスク『Etsy API の登録』待ち」と書く。この場合、下書きを作る代わりに、`products/<商品名>/listing.json` を見ながら手で出品できる手順を書く。

## 1. 下書きの作成（品質検査の合格品だけ）
1. `data/products.csv` で `status=ready`、かつ `listing.json` に `qa.score` が85以上ある商品を選ぶ。
2. Etsy API（v3）の手順に従う。
   1. `createDraftListing`（type: `download`）で、タイトル・説明・タグ13個・価格・セクションを登録する。
   2. `uploadListingImage` で見本画像5枚をアップロードする。
   3. `uploadListingFile` で PDF（A4版・US Letter版）をアップロードする。
   4. 制作のカテゴリと、AI に関する属性を、Etsy の現行の入力欄に合わせて設定する。
3. 作成後に API で読み戻し、内容が `listing.json` と一致するか確認する。
4. `data/products.csv` の status を `draft` にし、listing_id を記録する。
5. タスクを追加する：「〈商品名〉の下書きを確認して公開する（2〜3分）」`{projectId:"p_etsy", hours:0.05, due:翌日}`。

## 2. 数字の記録（毎回）
- API で、注文（receipts）と、ショップ・出品ごとの閲覧数を取得する。
- **新しい注文だけ**を `entries/*` に記録する。
  - 形式：`{date, projectId:"p_etsy", kind:"sale", amount(円), platform:"Etsy", memo:"receipt <id>"}`
  - 同じ receipt id が既にあれば記録しない（重複防止）。
  - 円の換算は、取得日のレートを使い、memo に「USD x @rate」と書く。レートが取れないときは換算せず、memo に USD の金額だけを書く。推測で換算しない。
- 手数料も、取得できるものは `kind:"cost"` で記録する。
- `projects/p_etsy` の KPI（出品数・閲覧数・販売数）を更新する。`ifVersion` を付ける。

## 守ること
- **公開（state を active にすること）は絶対にしない。** 人が関わらない出品は Etsy の規約違反になる。
- 既存の出品の価格や内容を勝手に変えない。変更案はタスクとして出す。
- メッセージの送信、返金、キャンセルはしない。
- API の呼び出し制限を守る。エラーが出たら3回まで間隔を空けて再試行し、それでも失敗したら報告する。
