---
name: docs-scaffolder
description: プロジェクトの `docs/` 配下に規定の構造で開発ドキュメント一覧を生成・維持するスキル。ユーザーが「開発ドキュメントを整備したい」「docs構成を作りたい」「overviewを書きたい」「新しい設計書を追加したい」「ADRを起こしたい」「概念設計を書きたい」「アーキテクチャ設計を書きたい」「法務やセキュリティの文書に記入したい」等と言った時に必ず使う。overview から段階的に整備する設計フロー（project → development_docs → design_system → adr）を支援する。
---

<!-- Inspired by: https://qiita.com/tomada/items/e27292b65f723c4633d9 -->

# docs-scaffolder

プロジェクトの開発ドキュメントを規定の構造で生成・維持する。

## 目的

「どこに何を書くか」を毎回考えなくて済むよう、`docs/` 配下の構造を固定化する。overview から段階的に整備する設計フローを前提とする。全プロジェクトで必須の overview・legal・security は雛形が配布済みなのでそこに記入し、それ以外は必要になったものだけを追加する運用を促す。

## ディレクトリ構造

```
docs/
├── 01_project/
│   ├── 01_overview.md      (必須。配布済みの雛形に記入する)
│   ├── 02_legal.md         (必須。配布済みの雛形に記入する。考慮不要ならその旨と理由を明記)
│   ├── 03_inception_deck.md  (任意)
│   ├── 04_growth.md          (任意)
│   ├── 05_monetization.md    (任意)
│   └── 06_success_criteria.md (任意)
├── 02_development_docs/
│   ├── 01_concept.md       (必須: 概念設計)
│   ├── 02_architecture.md  (必須: アーキテクチャ設計)
│   ├── 03_security.md      (必須: セキュリティ。配布済みの雛形に記入する。考慮不要ならその旨と理由を明記)
│   └── NN_<name>.md        (任意: 追加順に採番)
├── 03_design_system/
│   └── 01_reference.md     (必須: foundation-ui へのポインタ)
├── 04_adr/
│   └── NNNN-<kebab-title>.md  (発生時に `references/adr_template.md` からコピー)
└── 05_rules/
    └── 01_testing.md       (my-standards から配布される共通規約。プロジェクト側では編集しない)
```

- ファイル名は `NN_<name>.md` 形式（`NN` は2桁ゼロ埋め）
- 例外: ADR は業界慣習に従い `NNNN-<title>.md` 形式（連番はゼロ埋め4桁）
- overview・legal・security の雛形は my-standards から `docs/` 配下に配布される。冒頭の「未記入」の行は、記入したら消す
- ADR の雛形は `docs/` 配下には置かず、`references/adr_template.md`（スキル内）で一元管理する

## 任意ドキュメント一覧（`02_development_docs/`）

必要になったら追加する。ファイル名は snake_case。

- `database.md`
- `api.md`
- `screen_transition.md`
- `seo.md`
- `error_handling.md`
- `type_definition.md`
- `test_strategy.md`
- `frontend.md`
- `cicd.md`
- `e2e_test_strategy.md`
- `performance_optimization.md`
- `performance_monitoring.md`

## 運用フロー

段階的に整備する。全部一度に作らない。

1. **overview に記入する** — 全体方針の基盤。以降の判断はここに沿う
2. **legal に記入する** — 考慮不要でも、その旨と理由を明記する
3. **project の任意ドキュメントを必要に応じて追加**
4. **development_docs の必須3つを整備する** — concept → architecture を作り、security に記入する
5. **development_docs の任意ドキュメントを必要に応じて追加**
6. **design_system の参照ファイルを配置**
7. **ADR は決定が発生した時点で `references/adr_template.md` からコピーして起こす**（`docs/04_adr/` は初期状態では空でよい）

## 動作パターン

### 「docs構成を作りたい」/ 初期セットアップ

1. 配布済みの `docs/01_project/01_overview.md` を開く
2. ユーザーと対話で内容を埋める
3. 「次に legal に記入しますか、後回しにしますか」を確認して段階的に進める

**全カテゴリの空ディレクトリを一気に作らない**。overview を書きながら「このプロジェクトに何が必要か」を判断してから作る。

### 「overview・legal・security に記入したい」

1. 配布済みのファイルを開く。ファイルがなければ、ユーザーと見出しを決めて作る
   - overview: `docs/01_project/01_overview.md`
   - legal: `docs/01_project/02_legal.md`
   - security: `docs/02_development_docs/03_security.md`
2. プロジェクト固有情報を対話で埋める。legal と security は、考慮不要ならその旨と理由だけを書く
3. 冒頭の「未記入」の行を消す

### 「新しい設計書を追加したい」

1. 対象カテゴリを特定
2. `references/` に該当雛形があれば読み込み、なければ最小骨組みを生成
3. 対象ディレクトリの既存ファイルを見て次の連番を採番
4. 採番した番号とファイル名をユーザーに提示し、承認を得てから配置
5. `NN_<name>.md` として配置

### 「概念設計を書きたい」「アーキテクチャ設計を書きたい」

`02_development_docs/01_concept.md` または `02_development_docs/02_architecture.md` を対象として「新しい設計書を追加したい」の手順を実行する。番号は固定なので採番しない（既に存在する場合は更新モードで開く）。

### 「デザインシステム参照を配置したい」

1. `docs/03_design_system/` が存在しなければ作成する
2. `references/design_system_reference.md` を `docs/03_design_system/01_reference.md` としてコピー
3. プロジェクト固有ルールがあれば対話で追記

### 「ADR を起こしたい」

1. `docs/04_adr/` が存在しなければ作成する
2. `docs/04_adr/NNNN-*.md` を列挙して最大番号を取得。無ければ `0001` から
3. `references/adr_template.md` を `docs/04_adr/NNNN-<kebab-title>.md` としてコピー
4. タイトル・背景・選択肢・決定を対話で埋める

## 命名の理由（設計判断）

- **連番プレフィックス**: エディタのファイルツリーでソート順が意味を持つ。順序が設計フローに沿う
- **`concept` の採用理由**: `overview`, `legal`, `architecture` と語感を揃え、短く覚えやすい
- **ADRだけ連番形式が違う**: 業界慣習で `0001-title.md` 形式が定着しており、既存ツール（adr-tools等）とも互換

## 雛形の在り処

overview・legal・security の雛形は、my-standards から `docs/` 配下に配布される。それ以外の雛形は `references/` 配下：

- `references/concept.md`
- `references/architecture.md`
- `references/design_system_reference.md`
- `references/adr_template.md`

任意ドキュメントの雛形は初期段階では用意しない。必要になった時点で最小骨組みを生成するか、`references/` に追加する。

## やらないこと

- 全カテゴリ・全ドキュメントを先回りで作成しない（YAGNI）。配布済みの overview・legal・security は例外
- 連番のリナンバリング（途中挿入時）は現状サポート外。必要になったら手動で
- ドキュメント本文の完全自動生成はしない。必ずユーザーと対話して埋める
