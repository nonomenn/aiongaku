# アカウント設計書（Etsy・BOOTH・KDP・Payoneer）
作成：2026-12-03／作成者：エージェント（オーナーの確認待ち）

> この設計書は、12/6〜12/20 の開設作業（タスク e01・e02・b01・k01）でそのまま使えるように作っています。
> **注意：** Etsy は、ショップを開設するときに商品を最低1点登録する必要があります。1点目は制作担当が 12/5（土）に作るので、それを使って開設してください。
> アカウント開設・本人確認・お金の登録は、オーナー本人が行います。エージェントは代行しません。

---

## 0. 全体の設計方針

| 項目 | 方針 | 理由 |
|---|---|---|
| ブランド名 | 3つの販路で**同じブランド名**を使う | KDP の巻末から Etsy へ誘導しやすくなる。検索でも見つけてもらいやすい |
| 名義 | 実名は Etsy・Payoneer・KDP の登録（本人確認・税務）にだけ使う。表に出すのはブランド名と「作り手の短い紹介」 | 会社員の副業なので、身バレのリスクを下げる。ただし虚偽の経歴は書かない |
| 専用メール | 副業専用の Gmail を1つ作り、3つの販路と Payoneer をすべてそこに集める | 通知を1か所にまとめられる。本業のメールと混ざらない |
| 2段階認証 | すべてのアカウントでオンにする（認証アプリを推奨） | 売上を受け取るアカウントなので、乗っ取りを防ぐ |
| AI の開示 | 全商品に、同じ書き方の開示文を入れる（4章） | Etsy の規約（2026年10月改定）と KDP の規約に合わせる |
| 立ち位置 | **「日本在住の作り手による、本物の日本の学び」** | 手順書ルール3（一次情報）とルール7（オーナー自身の作品）にそのままつながる |

### 副業と本業の確認（オーナーが行う）
- 会社の就業規則で、副業が禁止または届出制になっていないか確認する。
- 住民税は、確定申告で「自分で納付（普通徴収）」を選ぶと、副業の所得が会社に伝わりにくくなります。ただし、自治体によって扱いが異なります。

---

## 1. ブランド名（決定案：JapanLearningPress）

オーナーの条件：海外の人が見て「日本のショップ」とひと目で分かり、信頼感がある名前。

| 候補 | ひと目で日本と分かるか | 信頼感 | 判定 |
|---|---|---|---|
| **JapanLearningPress**（17文字） | ◎ 先頭が「Japan」 | ◎ 「Press」は出版社を思わせる。KDPの出版社名にもそのまま使える | **採用案** |
| NihonStudyHouse（15文字） | ○ 「Nihon」を知らない人もいる | ○ | 予備 |
| JapanPaperStudio（16文字） | ◎ | ○ ただし、和紙を売る実物のショップと間違われやすい | 不採用 |

- **選んだ理由：**
  - 先頭の「Japan」で、検索結果でも日本のショップだと分かる。
  - 「Learning」で、何を売るショップか伝わる。
  - 「Press」で、出版社のような信頼感が出る。
  - Etsy・BOOTH・KDP（出版社名）・将来の自社サイトで、同じ名前を使える。
- **重複の確認：** 2026-12-03 にウェブ検索した範囲では、同じ名前のショップ・出版社は見つかりませんでした。
- **オーナーが開設時に確認すること：**
  1. Etsy の入力欄で、ショップ名が使えるか（空き・文字数・使える文字）。
  2. J-PlatPat と USPTO で、同じ名前の商標がないか。
- **使えなかったときの順番：** JapanLearningPress → JapanLearningPressJP → NihonStudyHouse

### ブランドの素材（作成済み：`accounts/brand/`）
| ファイル | 使う場所 |
|---|---|
| `shop_icon_1000.png` | Etsy のショップアイコン（500×500以上）、BOOTH のアイコン、KDP の出版社ロゴ |
| `banner_3360x840.png` | Etsy の大きいバナー |
| `banner_1200x300.png` | Etsy の小さいバナー、BOOTH のヘッダー |

- **デザインの考え方：**
  - 「学」の朱色の判子（日本の印鑑）で、日本らしさと本物の印象を出す。
  - 生成り色の紙と、明朝体風の英字で、落ち着いた信頼感を出す。
  - 右端に青海波（伝統の波模様）を入れる。
  - 他人の知的財産は使っていない。
- **キャッチコピー：** 「日本から、本物の日本を。」／ Printable Japanese learning & culture resources — made in Japan（日本で作った、日本語学習と日本文化の印刷教材）

## 2. Etsy ショップの設計

### 2-1. 基本設定
| 項目 | 設定 |
|---|---|
| ショップ名 | JapanLearningPress（1章で確認後） |
| ショップの言語 | 英語 |
| 国・通貨 | 日本／価格は**米ドル（USD）**で表示する |
| 受け取り | Payoneer（3章） |
| 配送 | デジタル商品のみなので不要（ダウンロード商品として登録する） |
| 開設時の費用 | 地域によっては開設手数料がかかることがあります。開設画面の金額を確認し、経費として記録してください |

### 2-2. ショップの見出し（Shop title、英語）
```
Japanese learning printables made in Japan – hiragana, kanji, seasons & culture for kids
```
（意味：日本で作った日本語学習プリント。子ども向けの、ひらがな・漢字・季節・文化）

### 2-3. ショップの紹介文（About、英語の下書き）
```
Konnichiwa from Japan!

JapanLearningPress makes printable learning resources about Japan –
Japanese writing practice, seasonal culture activities for kids,
and practical guides for families visiting Japan.

Everything is created by a Japan-based maker. Each product includes
details you only learn by living here: how families actually celebrate
Hinamatsuri, what the stroller route at a busy station really looks like,
which words Japanese first-graders practice first.

No characters, no logos – just original, accurate, real-life Japan.

How we use AI: we use AI tools to help with drafting, translation and layout.
Every page is checked, edited and approved by our Japan-based creator,
and all instructions are tested by hand. Details are in each listing.
```
- 「親」「教師」などの肩書きは、**オーナーに当てはまる場合だけ**追加します。事実でない経歴は書きません。
- 「all instructions are tested by hand」は、手順書ルール7どおりに実物で確かめて写真を載せる運用が前提です。運用が始まるまでは、この1文を外して載せてください。

### 2-4. お知らせ欄（Announcement）
```
New: Spring in Japan collection – Hinamatsuri, Hanami & Children's Day activities.
Instant digital download. Print at home in A4 or US Letter.
```
（意味：新作は春の日本コレクション。ひな祭り・花見・こどもの日のアクティビティ。すぐにダウンロードでき、A4と US Letter で家で印刷できる）

最初の春商品を出品してから載せてください。

### 2-5. ショップのセクション（商品の棚）
1. Learn Japanese – Hiragana & Katakana（日本語学習：ひらがな・カタカナ）
2. Japanese Seasons & Festivals for Kids（子ども向け：日本の季節と行事）
3. Homeschool Japan Unit Studies（ホームスクール向け：日本のユニットスタディ）
4. Japan Family Travel（家族の日本旅行）
5. Bundles & Save（まとめ売り）

「売れる型」が見えたら、分析・改善担当がセクションの見直しを提案します。

### 2-6. ショップのポリシー（英語の下書き）

**デジタルダウンロード（Digital downloads）**
```
This is a digital product. No physical item will be shipped.
Files are available to download immediately after payment from your Etsy account
(Purchases & Reviews). Files are provided as PDF in both A4 and US Letter sizes.
```
（意味：デジタル商品で、現物は届かない。支払い後すぐに Etsy アカウントの「Purchases & Reviews」からダウンロードできる。PDF を A4 と US Letter の両方で渡す）

**返品・返金（Returns）**
```
Because files are delivered instantly, we don't accept returns or exchanges.
If a file is damaged, missing pages, or doesn't open, message us and we will
fix it or send a replacement right away.
```
（意味：すぐに届く商品なので、返品・交換は受けない。ファイルが壊れている・ページが欠けている・開けない場合は、連絡があればすぐ直すか差し替える）

**使用条件（Terms of use）**
```
Personal & single-classroom use only. You may print as many copies as you need
for your own family or one classroom. Please do not resell, share, or upload
the files. For school-wide or commercial licenses, message us.
```
（意味：個人と1クラスでの使用に限る。自分の家族か1クラスの分なら何部でも印刷してよい。転売・共有・アップロードは不可。学校全体や商用のライセンスは要相談）

**プライバシー**
- Etsy の標準のプライバシーポリシーをそのまま使います。

### 2-7. FAQ（英語の下書き）
- **Q: What paper size?**（紙のサイズは？）
  A: Both A4 and US Letter are included.（A4と US Letter の両方が入っている）
- **Q: Is Japanese text accurate?**（日本語は正確？）
  A: Yes – written and checked by a native Japanese speaker living in Japan. Kana, romaji and English are provided.（日本在住の日本語話者が書いて確認している。かな・ローマ字・英語を付けている）
- **Q: Can I use this with my class?**（クラスで使える？）
  A: Yes, for one classroom. School-wide licenses are available on request.（1クラスなら可。学校全体のライセンスは要相談）

### 2-8. 返信の運用
- 英語の問い合わせは、エージェントが翻訳と返信案を作り、オーナーが確認して送ります。
- 目標は24時間以内の返信です。

---

## 3. Payoneer（12/6）
- Payoneer の登録名義は、Etsy の登録名義と同じにします（本人確認が一致しないと受け取れません）。
- 受取口座は、本業と別の銀行口座を推奨します。経費と売上を分けられ、確定申告が楽になります。
- 登録時に、次の2点をメモして管理アプリに記録してください。PLAN では「登録時に確認」になっている項目です。
  - 引き出し手数料
  - 為替の上乗せ率
- 日本アカウントの Etsy 決済手数料も、開設画面または請求書で確認し、同じように記録してください。

## 4. AI の開示文（全販路で共通）

### Etsy の商品説明の末尾（英語）
```
About this product: Created by a Japan-based maker. AI tools were used to assist
with [drafting text / translation / layout / illustrations]. All content was
reviewed, edited and fact-checked by the creator. Any how-to steps were tested by hand.
```
（意味：日本在住の作り手が作成。AIツールを［本文の下書き／翻訳／レイアウト／イラスト］の補助に使った。すべての内容は作り手が確認・編集・事実確認した。作り方の手順は実際に手で試した）

- ［］の中は、商品ごとに実際に使った範囲だけを残します。
- 作り方の手順がない商品では、最後の1文を消します。
- 手順書ルール7により、作り方のページにはオーナーが実物で作った写真を載せます。

### KDP
- 出版時の AI 申告の質問に、本文と画像それぞれについて正直に回答します（PLAN 3-3）。

### BOOTH
- 商品説明に、上の開示文の日本語版を入れます。

---

## 5. BOOTH（12/14）
| 項目 | 設定 |
|---|---|
| ショップ名 | JapanLearningPress（日本語の表記は「ジャパン・ラーニング・プレス」） |
| ログイン | pixiv アカウントが必要です。副業専用のメールで作成します |
| 紹介文 | 「日本在住の作り手が作る、日本の季節・ことばの学習プリント。英語と日本語の併記版もあります。」 |
| 商品 | Etsy 商品の日本語版・日英併記版のみ。新規制作はしない（PLAN 3-2） |
| 価格 | 円で設定。目安は Etsy のドル価格 × 120〜130円。国内の相場に合わせ、分析・改善担当が見直す |
| 匿名配送 | デジタル商品なので不要 |

## 6. Amazon KDP（12/20）
| 項目 | 設定 |
|---|---|
| アカウント | Amazon の個人アカウントとは別に、副業専用のメールで作ることを推奨 |
| 著者名 | 出版社名（Publisher）は「Japan Learning Press」にする。著者名はペンネームでもよい（KDP で認められている） |
| 税務情報 | W-8BEN を入力する。日米租税条約で、米国の源泉徴収率を下げられます。国籍・住所・マイナンバーの入力が必要です。入力内容はオーナーが確認します |
| 支払い | 日本の銀行口座 |
| 巻末の誘導 | 「Printable companion worksheets at JapanLearningPress on Etsy」（Etsy の JapanLearningPress で、本と一緒に使える印刷ワークシートを販売中） |

---

## 7. 開設当日のチェックリスト（オーナー用）
- [ ] 副業専用の Gmail を作り、2段階認証をオンにする
- [ ] 就業規則で副業の可否を確認する
- [ ] ブランド名の空き（Etsy・BOOTH）と商標を確認する（1章）
- [ ] Payoneer を登録し、手数料を管理アプリに記録する（12/6）
- [ ] Etsy を開設し、2章の文面を貼り付け、2段階認証をオンにする（12/7）
- [ ] 開設費用がかかった場合は、経費として管理アプリに記録する
- [ ] BOOTH を開設する（12/14）
- [ ] KDP を開設し、税務情報を入力する（12/20）
- [ ] 経費の記録を始める（PLAN 8章：所得が年20万円を超えたら確定申告）
