# PR(Pull Request) を簡単にローカルに取得する方法 (GitHub CLI を使う方法)

**前提条件**

* GitHub アカウントを持っていることが必要です。
* GitHub CLI 上で Chrome などの一般的なブラウザを開ける環境が必要です。(GitHub CLI  の認証に使用)

## GitHub CLI の入手

以下から GitHub CLI を入手してインストールします。
https://github.com/cli/cli/releases

## リポジトリの clone (本家の場合)

`gh repo clone sakura-editor/sakura`

## リポジトリの clone (fork の場合)

`gh repo clone your-account-name/sakura`

※ `your-account-name` は自分のアカウント名に読み替えてください。
※ fork の場合、remote origin に自分の fork の URL が設定され、upstream に https://github.com/sakura-editor/sakura.git が設定されます。

## PR の取得

例えば PR36 を取得したい場合

`gh pr checkout 36`

※ 本家か fork かで区別することなく PR を取得できます。

