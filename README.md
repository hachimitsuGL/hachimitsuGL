# 学生制作ポートフォリオ

HAL東京・高度情報学科での学習を通じて制作したプロジェクトを、学年別にまとめています。
Web開発から、Pythonを用いたハードウェア制御まで取り組んでいます。

## 2026年度 — 2年次制作

### [Raspberry Pi 温湿度モニター](https://github.com/hachimitsuGL/rpi-temperature-humidity-monitor)

*Python · Flask · Raspberry Pi · GPIO · HTML · CSS · JavaScript* ｜ **L2**

DHT11センサーで取得した温湿度を、OLED・5色LED・Webダッシュボードに表示するモニタリングシステムです。

<details>
<summary>制作詳細・AI活用範囲</summary>

物理ボタンで快適範囲を調整でき、ブラウザでは温湿度の推移をグラフで確認できます。ロジックの単体テストとGitHub Actionsによる自動テストも用意しています。

**開発方式：** AI協働開発（L2）

**担当範囲：** 企画・システム設計・ハードウェア選定・回路設計・配線・GPIO制御・ソフトウェア実装・実機検証

**AI活用範囲：** Python実装支援・OLED表示機能・Flaskバックエンド・Webダッシュボードの実装・リファクタリング・ドキュメント整備

</details>

## 2025年度 — 1年次制作

### [プライス道場（Price Dojo）](https://github.com/hachimitsuGL/price_dojo)

*HTML · CSS · JavaScript · Google Apps Script · Google スプレッドシート* ｜ **L2**

商品画像や商品名から価格を予想するブラウザゲームです。

<details>
<summary>制作詳細・AI活用範囲</summary>

制限時間付きの価格予想、スコア計算、ユーザー登録・ログイン、成績保存、ランキング表示などを実装しました。楽天・Yahoo!のAPIから商品情報を取得する仕組みも用意しています。

**開発方式：** AI協働開発（L2）

**担当範囲：** 企画・ゲームルール設計・UI設計・HTML/CSS実装・データ構造設計・動作検証

**AI活用範囲：** ゲームロジックおよびバックエンドの共同実装・ユーザー認証・タイマー・ランキング機能・外部API連携・システム統合・コード整理

</details>

### [魂の匠 宮崎英高](https://github.com/hachimitsuGL/Artist_MiyazakiHidetaka)

*HTML · CSS · JavaScript · Leaflet* ｜ **L1**

ゲームクリエイター・宮崎英高の作品や表現技法を紹介するWebサイトです。

<details>
<summary>制作詳細・AI活用範囲</summary>

作品紹介や芸術分析に加え、『ELDEN RING』の地図を利用したインタラクティブな閲覧ページを制作しました。

**開発方式：** AI支援開発（L1）

**担当範囲：** 企画・UI設計・ビジュアルデザイン・素材選定・フロントエンド実装

**AI活用範囲：** 実装補助・インタラクティブマップの共同実装・文章生成・芸術分析コンテンツの生成・デバッグ・公開時のコード整理

</details>

### [Long Distance Cycling Guide](https://github.com/hachimitsuGL/long-distance-cycling-guide)

*HTML · CSS · JavaScript* ｜ **L2**

長距離サイクリングの楽しさやルート、自転車の選び方を紹介するWebサイトです。

<details>
<summary>制作詳細・AI活用範囲</summary>

東アジアのサイクリングルートの比較・並び替え、自転車の仕様比較、画像スライダーなどを実装しました。

**開発方式：** AI協働開発（L2）

**担当範囲：** 企画・機能設計・ワイヤーフレーム作成・UI設計・フロントエンド実装

**AI活用範囲：** CSS実装補助・JavaScript共同実装・情報収集・文章生成・デバッグ・コード整理

</details>

---

<details>
<summary>生成AIの活用方針・開発方式の定義</summary>

### 生成AIの活用方針

生成AIを、学習・開発効率の向上・品質改善のためのツールとして積極的に活用しています。
各プロジェクトでは、開発方式・自身の担当範囲・AI活用範囲を明記し、制作過程の透明性を重視しています。
AIによって生成されたコードについても、技術的な理解・動作確認・品質管理を重視しています。

### 開発方式の分類（L0〜L3）

| 区分 | 開発方式 | 定義 |
| --- | --- | --- |
| L0 | 自主開発（Manual Development） | 生成AIを原則として使用せず、自ら設計・実装を行う。 |
| L1 | AI支援開発（AI-Assisted Development） | 主な設計・実装を自ら行い、AIを調査・質問・デバッグ・部分的な実装補助などに活用する。 |
| L2 | AI協働開発（AI-Collaborative Development） | 自ら企画・設計を主導し、主要機能の実装や改善をAIと協働して進める。 |
| L3 | AI駆動開発（AI-Driven Development） | 自ら要件定義・技術的な意思決定・成果物の検証を担当し、実装の大部分をAIに委ねる。 |

この分類は本ポートフォリオ独自の基準であり、技術力や作品の優劣、AIが生成したコードの割合を示すものではありません。
開発方式は主に初期制作時の設計・実装における分担を基準としており、公開時のコード整理やリファクタリングなど、後から行った作業でのAI活用についても各プロジェクトに記載しています。
担当範囲とAI活用範囲は、共同で取り組んだ作業について重複する場合があります。

</details>

---

各プロジェクトの実装詳細や起動方法は、それぞれのリポジトリのREADMEをご覧ください。
