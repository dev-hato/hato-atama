---
root: false
targets:
  - "*"
globs:
  - ".github/workflows/**/*"
  - "scripts/super_linter/**/*"
  - "scripts/release/update_package/**/*"
  - ".golangci.yml"
  - ".gitleaks.toml"
  - ".hadolint.yaml"
  - ".jscpd.json"
  - ".prettierignore"
  - ".textlintrc"
  - ".tool-versions"
  - "eslint.config.mjs"
  - "test/e2e/.eslintrc.json"
  - "package.json"
description: Super-Linterの検査を維持するためのルール
---

# Super-Linterの維持

- Super-Linterのワークフロー（`.github/workflows/super-linter.yml`）と、そこで有効になっている各言語の検査を維持する。既存の検査対象と、違反時にCIが失敗する動作を維持すること。
- 検査を無効化し、別のAction・ジョブ・コマンドへ移すこともSuper-Linterからの離脱として扱う。検査の削除・無効化・移管を独断で行わない。
- 条件分岐、除外フィルタ、`continue-on-error`などで検査を省略したり、失敗を無視したりしない。
- 例外は、ユーザーが対象の削除・無効化・移管を明示的に指示した場合に限る。バージョン更新やCI修正の依頼を、これらの変更の許可と解釈しない。
- 通常の不具合修正や対応版への更新は、検査対象と失敗判定を維持する範囲で進めてよい。互換性不足を解消できない場合は、失敗ログと公式の対応状況を報告し、独断で迂回しない。

Goは`super-linter.yml`の`golangci-lint`ジョブで検査しているため、`VALIDATE_GO`と`VALIDATE_GO_MODULES`は`false`にしています。
この設定だけを見て、Goの検査が無効になっていると判断しないこと。`golangci-lint`ジョブも、Super-Linterの検査と同じように維持すること。
