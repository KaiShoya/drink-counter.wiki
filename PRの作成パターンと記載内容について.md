# 1種類の機能・不具合等をリリースする場合
1. mainブランチへPRを作成する（prefixは「ブランチ命名規則とバージョン更新規則」を参照）
    1. PR名: `{prefix}: 修正内容の概要`
    1. Description: `fix {issue番号}` + 修正内容の詳細
    1. releaseラベルを付ける（`release:magor` `release:minor` `release:patch`）
1. Github Actionsチェック
1. PRマージ

```mermaid
gitGraph
  checkout main
  commit
  checkout main
  commit
  branch feature/999_xxx_xxxx
  checkout feature/999_xxx_xxxx
  commit
  commit
  commit id: "auto commit" tag: "v0.0.0" type: HIGHLIGHT
  checkout main
  merge feature/999_xxx_xxxx TAG: "リリース"
```

# 複数の機能・不具合等をリリースする場合、mainブランチからreleaseブランチ(release/v0.0.0)を作成する
1. releaseブランチへPRを作成する（prefixは「ブランチ命名規則とバージョン更新規則」を参照）
    1. PR名: `{prefix}: 修正内容の概要`
    1. Description: `fix {issue番号}` + 修正内容の詳細
    1. releaseラベルを付ける（`release:magor` `release:minor` `release:patch`）
1. releaseブランチからmainブランチへPRを作成する
    1. PR名: `release: v0.0.0`
    1. Description: `fix {issue番号}` + 修正内容の詳細（修正した機能分）
    1. releaseラベルを付ける（`release:magor` `release:minor` `release:patch`）
1. Github Actionsチェック
1. PRマージ

```mermaid
gitGraph
  checkout main
  commit
  checkout main
  commit
  branch release/v0.0.0
  branch feature/999_xxx_xxxx
  branch bugfix/999_xxx_xxxx
  checkout feature/999_xxx_xxxx
  commit
  commit
  checkout bugfix/999_xxx_xxxx
  commit
  checkout release/v0.0.0
  merge feature/999_xxx_xxxx
  merge bugfix/999_xxx_xxxx
  commit id: "auto commit" tag: "v0.0.0" type: HIGHLIGHT
  checkout main
  merge release/v0.0.0 TAG: "リリース"
```
