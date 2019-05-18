# azure-pipelines の導入について

AppVeyor 以外の選択肢として azure-pipelines の導入を進めている。

- サクラエディタのazure-pipelines: https://dev.azure.com/sakuraeditor/sakura
- ビルドの成果物: https://dev.azure.com/sakuraeditor/sakura/_build?definitionId=3

- azure-pipelines の利用方法とか
> 当分の間は appveyor と azure pipelines との併用になると思います([#65](https://github.com/sakura-editor/management-forum/issues/65)より)

> cppcheck や doxygen の処理を appveyor で実行するのはやめてazure pipelines のみで動かすように考えています。
> これにより appveyor のビルド時間を削減できると考えています。([#819](https://github.com/sakura-editor/sakura/pull/819#issuecomment-478320055)より)


# 個人用環境の作り方

- 自分で検証するために azure-pipelines を使えるようにする手順です。
- 事前に [sakura-editor/sakura](https://github.com/sakura-editor/sakura) を fork して自分のリポジトリ(例: [takke/sakura](https://github.com/takke/sakura))を作っておく。
- https://azure.microsoft.com/ja-jp/services/devops/pipelines/ を開き、「Pipelines の使用を無料で開始する」ボタン押下

![2019-04-05_10h26_51](https://user-images.githubusercontent.com/73930/55598806-9bf56000-578f-11e9-9f16-9ea9861e19a5.png)

- Microsoft アカウントでログイン
- Get started with Azure DevOps で規約に同意して Continue

![2019-04-05_10h27_55](https://user-images.githubusercontent.com/73930/55598833-ac0d3f80-578f-11e9-8581-a9f159178063.png)

- プロジェクトを作る : "my-sakura-editor" など
- 接続先として GitHub を選ぶ

![2019-04-05_10h30_46](https://user-images.githubusercontent.com/73930/55598850-c5ae8700-578f-11e9-93be-97683f9f7abd.png)

- fork した sakura-editor を選ぶ

![2019-04-05_10h33_36](https://user-images.githubusercontent.com/73930/55598862-db23b100-578f-11e9-877c-2dc1b247d24e.png)

- yaml が表示されるので問題なければ Run する

- 作成したパイプラインが実行される。該当プロジェクトには https://dev.azure.com/(アカウント名)/my-sakura-editor/ のような URL でアクセスできる。

# PR をリビルドしたいとき

- `/AzurePipelines run` というコメントを PR に書くことによって、PR のリビルドができます。( `/azp run` でも OK )

  参考
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops&tabs=yaml#comment-triggers
  * https://github.com/sakura-editor/sakura/pull/895#issuecomment-493664689

# 関連 Issue & PR

- [Azure Pipelines を調査する · Issue \#446 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/issues/446)
- [azure pipelines の導入 · Issue \#65 · sakura\-editor/management\-forum](https://github.com/sakura-editor/management-forum/issues/65)
- [azure\-pipelines のファイルを追加 by m\-tmatma · Pull Request \#819 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/pull/819)
- [Appveyor 専用の環境変数を汎用的なものに定義しなおす · Issue \#821 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/issues/821)
- [azure pipelines でインストーラのビルドを行う by m\-tmatma · Pull Request \#826 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/pull/826)

## 関連

* [関連チケット](https://github.com/sakura-editor/sakura/issues?utf8=%E2%9C%93&q=label%3A%22azure+pipelines%22)
* [関連PR](https://github.com/sakura-editor/sakura/pulls?utf8=✓&q=is%3Apr+label%3A%22azure+pipelines%22)

## TIPS

### CI の badge の張り付け方

* [Add a CI status badge to your repository](https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started-yaml?view=azure-devops#get-the-status-badge)

### azure pipelines で環境変数の暗号化を行う方法

* [Set and use an encrypted environment variable](https://github.com/Microsoft/azure-pipelines-agent/issues/1982)
* [Variable Secrets](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch&viewFallbackFrom=vsts#secret-variables)
* [Validate contributions from forks](https://docs.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops#validate-contributions-from-forks)






