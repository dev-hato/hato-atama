---
root: true
targets:
  - "*"
globs:
  - "**/*"
description: 本リポジトリで作業する際のAIエージェント向けのガイド
---

# エージェント向け作業ルール

- 起動・検証・依存関係の同期は`README.md`、Cypressの対象と再試行は`test/e2e/README.md`を参照する。
- AIエージェント向けのルールは、`.rulesync/rules/`を編集してから`npx --no-install rulesync generate`で生成する。生成されるファイルは直接編集しない。
- レビューで脆弱性を見つけた場合は、公開のIssueやPRに詳細を書かず、まず報告する。
- force pushは、PRにレビューがついていない場合に限り行ってよい。
  - rebaseやamendなどで履歴を書き換える前に、書き換えの対象に含めるリモートブランチの先端のSHAを記録する。
  - push時は、`git push --force-with-lease=<ブランチ名>:<記録したSHA>`のように、事前に記録したSHAを期待値として指定する。push直前に取得し直した先端のSHAを期待値に使わない。書き換え中に追加されたコミットを上書きしてしまうため。
  - 記録後に別の人やbotがコミットを追加して先端が変わり、pushが拒否された場合は、そこで中止する。期待値を指定しない`--force`や`--force-with-lease`で上書きしない。
- PRにレビューがついている場合は、PRのタイムラインの時系列を崩さないよう、force pushせずに追加コミットで対応する。
