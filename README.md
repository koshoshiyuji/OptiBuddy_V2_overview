# OptiBuddy V2

ヒアリングシートに業務を言葉で書いて添付すると、AI が最適化アプリ（データの変換・ソルバー・結果の画面）を作り、自動で点検してから登録します。数式もプログラムも書く必要はありません。

このリポジトリは紹介用です。ソースコードは含みません。

## 操作動画（1分54秒）

[![操作動画（1分54秒）](https://img.youtube.com/vi/yAxRuZrJ4ps/maxresdefault.jpg)](https://www.youtube.com/watch?v=yAxRuZrJ4ps)

イベント会場のブース枠に出店者を割り当てる業務を、ヒアリングシートの添付から登録し、計画を作るまでを実際の画面で紹介しています。

## できること

| 内容 | 説明 |
|---|---|
| 業務の登録 | ヒアリングシート（Markdown／テキスト）を添付するだけで、新しい業務を登録できる |
| 自動点検 | 登録前に、ヒアリングとの意味の食い違いと、実際に解いた結果を確認する。残った指摘は「AIに直させる」で直せる |
| 自動操縦モード | 確認の質問にも AI がヒアリングシートをもとに答え、人の操作なしで登録まで進める |
| 同梱の業務 | シフト作成、配車、設備の割り当て、投資案件の選定など21業務をそのまま試せる |
| 解けないとき | 入りきらない場合も計画を止めず、できるだけ多く割り当てて、残りを問題点として一覧にする |
| 運用 | ログインと役割（管理者・登録者・利用者）、監査ログ、結果の保存、登録した業務を前の時点に戻す復元ポイント、バックアップ |

解くエンジンは、標準では Google OR-Tools の CP-SAT と SCIP（どちらもオープンソース）です。CPLEX がなくても、同梱の業務を解くことも新しい業務を登録することもでき、追加のインストールは要りません。CPLEX をお持ちの場合は、設定で切り替えて使うこともできます。

## 動かすのに必要なもの

- macOS、Windows、Linux のいずれか（Python 3.11）
- Anthropic の API キー（新しい業務の登録に使う。同梱の業務を解くだけなら不要）

## 評価版について

評価を希望される方は、下の問い合わせ先までご連絡ください。評価用の配布パッケージ（zip）を、お知らせいただいたメールアドレス宛てに Google ドライブで共有します。GitHub のアカウントは不要です。

- 評価目的に限ってご利用いただけます（本番業務での利用、第三者への開示・再配布には別途契約が必要です）
- 配布パッケージは展開後、`setup` → `start` の2つを実行するだけで起動します（Node.js は不要）

## V1 との関係

| | V1（公開版） | V2 |
|---|---|---|
| ライセンス | Business Source License 1.1。自社業務での本番利用は無償 | 非公開。評価は招待制、本番利用は個別の契約 |
| 提供方法 | GitHub で公開（v1.0.0）：https://github.com/koshoshiyuji/OptiBuddy_V81_public | 招待した方に、版ごとの配布パッケージで提供 |
| 今後 | セキュリティ修正のみ | 新しい機能は V2 にのみ追加 |

V1 は、これまでどおり無償で使い続けられます。

## お問い合わせ

optibuddy.contact@gmail.com

## ライセンス

Copyright (c) 2026 Yuji Ishii. All rights reserved.

---

## English summary

OptiBuddy V2 turns a plain-language hearing sheet into a working optimization app (data converter, solver and result views), checks it automatically, and registers it — no formulas or code required. It runs on Google OR-Tools CP-SAT and SCIP by default (no CPLEX required). V1 remains public under the Business Source License 1.1 and receives security fixes only; new features go into V2. This repository is an overview only and contains no source code.

An evaluation package is shared via Google Drive on request: optibuddy.contact@gmail.com (evaluation use only).
