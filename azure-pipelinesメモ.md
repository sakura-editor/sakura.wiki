# azure-pipelines の導入について

AppVeyor 以外の選択肢として azure-pipelines の導入を進めている。

- サクラエディタのazure-pipelines: https://dev.azure.com/sakuraeditor/sakura
- ビルドの成果物: https://dev.azure.com/sakuraeditor/sakura/_build?definitionId=3

- azure-pipelines の利用方法とか
> 当分の間は appveyor と azure pipelines との併用になると思います([#65](https://github.com/sakura-editor/management-forum/issues/65)より)

> cppcheck や doxygen の処理を appveyor で実行するのはやめてazure pipelines のみで動かすように考えています。
> これにより appveyor のビルド時間を削減できると考えています。([#819](https://github.com/sakura-editor/sakura/pull/819#issuecomment-478320055)より)


# 関連 Issue & PR

- [Azure Pipelines を調査する · Issue \#446 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/issues/446)
- [azure pipelines の導入 · Issue \#65 · sakura\-editor/management\-forum](https://github.com/sakura-editor/management-forum/issues/65)
- [azure\-pipelines のファイルを追加 by m\-tmatma · Pull Request \#819 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/pull/819)
- [Appveyor 専用の環境変数を汎用的なものに定義しなおす · Issue \#821 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/issues/821)
- [azure pipelines でインストーラのビルドを行う by m\-tmatma · Pull Request \#826 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/pull/826)

## 関連

* [関連チケット](https://github.com/sakura-editor/sakura/issues?utf8=%E2%9C%93&q=label%3A%22azure+pipelines%22)
* [関連PR](https://github.com/sakura-editor/sakura/pulls?utf8=✓&q=is%3Apr+label%3A%22azure+pipelines%22)


