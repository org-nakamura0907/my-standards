# my-standards

## セットアップ

### 前提条件

このプロジェクトを動かすには、以下のツールがインストールされている必要があります。

- Nix（flakes有効)
- direnv

### 環境の起動

ターミナルでプロジェクトルートに移動して、以下のコマンドを実行する。

```bash
direnv allow
```

## 使い方

### プロジェクトへの適用

```bash
copier copy https://github.com/org-nakamura0907/my-standards.git .
```

### 言語テンプレートからの拡張

言語テンプレート側は `template/lang.just` と `template/lefthook.lang.yml` を提供することで拡張できる。

- `lang.just`: `fmt` / `lint`（`lint-common` を呼び出し + 言語固有） / `test` / `build` / `dev` を定義
- `lefthook.lang.yml`: `fmt` など言語固有の pre-commit フックを追加
