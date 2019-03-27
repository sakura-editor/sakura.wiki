# リリース時にやること

## 主にやること

- リリースするバージョン名を決める => "v2.4.0-alpha1" など
- リリースブランチを作成する
- バージョン名に " dev" を含まないようにするために `githash.bat` を書き換える

変更しなかった場合⇒ 
![2019-03-27_11h32_07](https://user-images.githubusercontent.com/73930/55046182-f56cd900-5083-11e9-948a-df76454b5999.png)

- HTMLヘルプ中のバージョン番号も変更する？ -> https://github.com/sakura-editor/sakura/issues/384

- `githash.bat` をコミットする
  - コミットメッセージは "[ci skip] prepare release" のように ここでは ci を省略します。

- CHANGELOG.md の自動生成と更新(PR)

- ここにタグを打ち、push する
  - AppVeyor でタグによるビルドが行われます。

- リリース物作成

- リリース前の疎通確認

- リリース
  - タグから GitHub の [Release](https://github.com/sakura-editor/sakura/releases) を作ります。



## リリース前の疎通確認方法
- bregonig.dll
    - grep実行
- ctags.exe
    - タグファイル作成
- sakura.exe
    - 起動、ファイル編集、保存
- sakura_lang_en_US.dll
    - 英語モード切替
- インストーラー
    - インストール、アンインストール


## 関連 Issues
- [次回リリースのバージョン番号の決定 #71](https://github.com/sakura-editor/sakura/issues/71)
- [リリースに関して · Issue \#52 · sakura\-editor/management\-forum](https://github.com/sakura-editor/management-forum/issues/52)
- [開発中のバージョン表記について · Issue \#685 · sakura\-editor/sakura](https://github.com/sakura-editor/sakura/issues/685)

## リリース時期、リリース内容、バージョン番号
- [#71](https://github.com/sakura-editor/sakura/issues/71) で議論中。



# 次バージョンのリリースノート(Change Log)

## 前バージョン (v2.3.2.0, rev4180, 2017-05-02) のリリースノート
- http://sakura.qp.land.to/?cmd=read&page=History%2F2.3.2.0

## リリースノートの作り方

- [CHANGELOG.mdについて](https://github.com/sakura-editor/sakura/wiki/CHANGELOG.md%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) 参照。
