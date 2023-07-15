Welcome to the csv2md-shortcut wiki!

## 開発フロー

```mermaid
gitGraph
    commit
    commit
    branch develop
    checkout develop
    commit
    branch issue-XXX
    checkout issue-XXX
    commit
    checkout develop
    merge issue-XXX
    checkout main
    merge develop tag: "vX.X.X"
    commit
```

- `main` <- `develop` merge 時に `git tag` と GitHub Release の自動作成が行われる