正式リリースの際に [sakura-editor/sakura/CHANGELOG.md](https://github.com/sakura-editor/sakura/blob/master/CHANGELOG.md) を更新します。

[changelog-sakura](https://github.com/sakura-editor/changelog-sakura) のリポジトリで自動生成される [CHANGELOG.md](https://ci.appveyor.com/project/sakuraeditor/changelog-sakura/build/artifacts) を元に作成しています。


# 自動生成とラベル付けについて

[changelog-sakura](https://github.com/sakura-editor/changelog-sakura) は主に下記のルールで CHANGELOG.md を作ってくれます。

- [sakura-editor/sakura](https://github.com/sakura-editor/sakura) リポジトリの PR と Issue から作ってくれます。
- CI,management,refactoring,duplicate などのラベルが付いていると抽出されません。
  - 各ラベルの説明に【ChangeLog除外】と書いています。
  - 具体的には [makeChangeLog.batのEXCLUDELABELS](https://github.com/sakura-editor/changelog-sakura/blob/d92280ec4759af4b8bed4e2707c31db7f1ddd602/makeChangeLog.bat#L10) 記述のラベルが除外されます。
- 下記のルールで分類されます。

| PRやIssueのラベル | 分類 |
| --- | --- |
| `enhancement`          | 機能追加 |
| `bug`                  | バグ修正 |
| `specification change` | 仕様変更 |
| 上記以外のPR            | その他変更 |
| 上記以外のIssue         | Closed issues |

```
 【sakura-editor/sakura リポジトリ】                                                  
    [PR と Issue]                                                                       
        ↓                                                                              
        ↓                 【sakura-editor/changelog-sakura リポジトリ】
     ラベル除外、自動分類    [AppVeyor + github-changelog-generator]
        ↓                                                                              
    [CHANGELOG.md]                                                                      
        ↓
        ↓ リリース時に手動で整形してコミットする
        ↓
 【sakura-editor/sakura リポジトリ】                                                  
    [CHANGELOG.md]
```

# リリース時にやること

- 自動生成された CHANGELOG.md をコミットします。基本コピペです。
- Issue は不要なのでコピペしません。
  - Issue を除外するために正規表現で `^-.*?[^)]\)\n` を除去しています。
  - `**Closed issues:**` は不要なので除去しています。
- 例えばこんな感じのPRを作ります⇒ [CHANGELOG\.md を追加する by takke · Pull Request \#813 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/pull/813)


# CHANGELOG.md スナップショット

[CHANGELOG.mdスナップショット](https://github.com/sakura-editor/sakura/wiki/CHANGELOG.md%E3%82%B9%E3%83%8A%E3%83%83%E3%83%97%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88)


# 関連情報

- https://github.com/sakura-editor/changelog-sakura/pull/13
- https://github.com/sakura-editor/management-forum/issues/53
- https://github.com/sakura-editor/changelog-sakura/issues/3
- https://github.com/sakura-editor/changelog-sakura/pull/1
