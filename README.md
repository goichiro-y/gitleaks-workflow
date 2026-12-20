# gitleaks-workflow

秘密（トークンなど）がコミットに混ざっていないかを [gitleaks](https://github.com/gitleaks/gitleaks) で検査する、GitHub Actions の共通ワークフローです。呼んだ側のリポジトリの履歴全体を検査します。

このリポジトリは公開です。秘密、リポジトリの一覧、個別の設定は置きません。

## 使い方

呼ぶ側の `.github/workflows/gitleaks.yml` に次を置きます。

```yaml
name: gitleaks

on:
  push:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  gitleaks:
    uses: goichiro-y/gitleaks-workflow/.github/workflows/gitleaks.yml@main
```

誤検知の除外は、呼ぶ側の `.gitleaksignore` と `.gitleaks.toml` に置きます。

## 版を上げるとき

`.github/workflows/gitleaks.yml` の `GITLEAKS_VERSION` を変えます。`main` に入れると、呼ぶ側のすべてに次の実行から効きます。先にブランチで Actions が成功することを確かめます。
