# OptiBuddy V2

ヒアリングシートに業務を言葉で書いて添付すると、AI が最適化アプリ（データの変換・ソルバー・結果の画面）を作り、自動で点検してから登録します。数式もプログラムも書く必要はありません。

**評価版を無料でダウンロードできます（最長31日間、評価の目的に限ります）。申し込みは要りません。**

## 操作動画（1分54秒）

[![操作動画（1分54秒）](https://img.youtube.com/vi/yAxRuZrJ4ps/maxresdefault.jpg)](https://www.youtube.com/watch?v=yAxRuZrJ4ps)

イベント会場のブース枠に出店者を割り当てる業務を、ヒアリングシートの添付から登録し、計画を作るまでを実際の画面で紹介しています。

## 評価版を試す

1. [Releases](https://github.com/koshoshiyuji/OptiBuddy_V2_overview/releases/latest) から `OptiBuddy-Evaluation-2.1.1.zip` をダウンロードして展開する
2. Python 3.11 を入れる（ほかの版では動きません。Node.js と CPLEX は不要）
3. セットアップと起動をする

| | Windows | Mac / Linux |
|---|---|---|
| セットアップ（1回だけ） | `setup.bat` | `./setup.sh` |
| 起動 | `start.bat` | `./start.sh` |

4. ブラウザで `http://localhost:5000/` を開く

同梱の業務を解くだけなら、API キーは要りません。新しい業務の登録には、Anthropic の API キーが要ります（API の料金はご自身の負担です）。くわしくは、zip の中の `README_FIRST.md` と `EVALUATION.md` にあります。

## できること

| 内容 | 説明 |
|---|---|
| 業務の登録 | ヒアリングシート（Markdown／テキスト）を添付するだけで、新しい業務を登録できる |
| 自動点検 | 登録前に、ヒアリングとの意味の食い違いと、実際に解いた結果を確認する。残った指摘は「AIに直させる」で直せる |
| 自動操縦モード | 確認の質問にも AI がヒアリングシートをもとに答え、人の操作なしで登録まで進める |
| 解けないとき | 入りきらない場合も、多くの業務では計画を止めずにできるだけ割り当て、残りを問題点として一覧にする |

解くエンジンは、標準では Google OR-Tools の CP-SAT と SCIP（どちらもオープンソース）です。

## 評価版と有償版

| 機能 | 評価版 | 有償版 |
|---|---|---|
| 新しい業務の登録、自動点検、自動操縦モード | ○ | ○ |
| 同梱の業務 | 6業務（看護師シフト、トラック配送、会議室、店舗の配置、ライン切替、自動車の投入順序） | 21業務 |
| ログインと役割、監査ログ | ○ | ○ |
| 計画の結果の保存 | なし | ○ |
| 登録した業務を前の時点に戻す復元ポイント | なし | ○ |
| バックアップ・復元・版の入れ替え | なし | ○ |
| 更新の受け取り、サポート | なし | ○ |
| 使える範囲 | 最長31日間、評価の目的だけ | 契約による（本番の業務で使える） |

評価版は、本番の業務には使えません。zip をほかの人に渡すこともできません（このページを案内してください）。ライセンスは、公開されている定型の試用ライセンス [PolyForm Free Trial 1.0.0](https://github.com/polyformproject/polyform-licenses/blob/1.0.0/PolyForm-Free-Trial-1.0.0.md) です。日本語の説明は、zip の中の `LICENSE-FAQ.md` にあります。

評価版の一部は、コンパイル済みの形で入っています。このリポジトリには、ソースコードを置いていません。

## V1 との関係

| | V1（公開版） | V2 |
|---|---|---|
| ライセンス | Business Source License 1.1。自社業務での本番利用は無償 | 評価版は PolyForm Free Trial 1.0.0（最長31日間・評価の目的だけ）。本番利用は個別の契約 |
| 提供方法 | GitHub で公開（v1.0.0）：https://github.com/koshoshiyuji/OptiBuddy_V81_public | 評価版はこのリポジトリの Releases |
| 今後 | セキュリティ修正のみ | 新しい機能は V2 にのみ追加 |

V1 は、これまでどおり無償で使い続けられます。V1 で登録した業務を V2 に引き継ぐことはできません。

## お問い合わせ

有償版、評価の期間の延長、不具合の連絡: optibuddy.contact@gmail.com

## ライセンス

Copyright (c) 2026 Yuji Ishii. All rights reserved.

---

## English summary

OptiBuddy V2 turns a plain-language hearing sheet into a working optimization app (data converter, solver and result views), checks it automatically, and registers it. No formulas or code are required. It runs on Google OR-Tools CP-SAT and SCIP by default.

**A free evaluation edition is available from [Releases](https://github.com/koshoshiyuji/OptiBuddy_V2_overview/releases/latest)** (PolyForm Free Trial License 1.0.0: evaluation only, less than 32 consecutive days; no sign-up). Extract the zip, install Python 3.11, run `setup.bat` / `./setup.sh`, then `start.bat` / `./start.sh`, and open `http://localhost:5000/`. Solving the six bundled operations needs no API key; registering a new operation needs your own Anthropic API key.

The evaluation edition does not include saved results, restore points, backup and version upgrade, updates or support, and may not be used in production or redistributed. See `EVALUATION.en.md` and `LICENSE` in the zip. V1 remains public under the Business Source License 1.1.

Contact: optibuddy.contact@gmail.com
