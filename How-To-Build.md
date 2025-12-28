# How To build

サクラエディタを自分でビルドする方法を説明します。
通常はビルド済みバージョンをダウンロードして使ってください。

----
## 基本的なビルド手順

基本的には `sakura.sln` を開いてビルドするだけです。


1. `sakura.sln` を開きます。  
[<img src="https://user-images.githubusercontent.com/3253151/65830645-34f2d700-e2ec-11e9-9999-53a97bf4a559.png" width="640">](https://user-images.githubusercontent.com/3253151/65830645-34f2d700-e2ec-11e9-9999-53a97bf4a559.png)
2. `ビルド` -> `構成マネージャー` を開きます。  
[<img src="https://user-images.githubusercontent.com/3253151/65830914-ded36300-e2ee-11e9-9a83-f7b641211b0a.png" width="320">](https://user-images.githubusercontent.com/3253151/65830914-ded36300-e2ee-11e9-9a83-f7b641211b0a.png)
3. `アクティブ ソリューション構成` を `Release` に変更して `構成マネージャー` を閉じます。  
[<img src="https://user-images.githubusercontent.com/3253151/65830671-8bf8ac00-e2ec-11e9-8ffd-5e31d5c96003.png" width="320">](https://user-images.githubusercontent.com/3253151/65830671-8bf8ac00-e2ec-11e9-8ffd-5e31d5c96003.png)
[<img src="https://user-images.githubusercontent.com/3253151/65830976-3a055580-e2ef-11e9-9691-8d71dd5ec995.png" width="320">](https://user-images.githubusercontent.com/3253151/65830976-3a055580-e2ef-11e9-9691-8d71dd5ec995.png)  
4. `ビルド` -> `ソリューションのビルド` を実行します。


----
## ビルドに必要なツール

- [Windows 10](https://www.microsoft.com/ja-jp/software-download/windows10) … サクラエディタは Windows 向けアプリです。AndroidやiOS、UNIXでは使えません。開発環境として用意する場合の推奨OSは最新版Windows(`Windows 10 Pro 64bit`)です。
- [Visual Studio](https://visualstudio.microsoft.com/vs/) … C++のコンパイラを含む統合開発環境です。サクラエディタをビルドするには `Visual Studio 2017` 以降が必要です。`Visual Studio` には複数のエディションが存在しますが、日本向けに出荷されているエディション `(Community, Professional, Enterprise)` であればどのエディションでも構いません。`Visual Studio` には macOS 版が存在しますが、macOS版でのビルドは検証されていません。もっとも多くのメンバーが検証しているバージョンは `Visual Studio 2017 Community (Windows版)` です。とくにこだわりがなければ `Visual Studio 2019 Community (Windows版)` を利用してください。([インストール方法](#Visual-Studio-のインストールオプション))
- [Git for Windows](https://gitforwindows.org/) … GitHub のソースコードを取得するのに必要なツールです。zip版ビルドの場合はなくても構いません。Visual Studio 同梱版ではなく、公式サイトから個別インストールすることをお勧めします。
- [CMake](https://cmake.org/cmake/help/v3.15/) … GoogleTest のビルドに必要なツールです。Visual Studioに同梱されています。とくにこだわりがなければ Visual Studio に同梱されるバージョンを利用してください。
- [Ninja](https://ninja-build.org/) … GoogleTest のビルドに必要なツールです。Visual Studioに同梱されています。とくにこだわりがなければ Visual Studio に同梱されるバージョンを利用してください。
- [7-zip](https://www.7-zip.org/) … zipフォーマットの圧縮解凍ツールです。Windowsに標準搭載されるzipユーティリティよりも高速に動作します。ビルド用スクリプトで正規表現ライブラリのアーカイブを解凍するために利用しています。
- [PowerShell](https://github.com/PowerShell/PowerShell) … コマンドプロンプト後継のCLIです。
- [Visual Studio Locator](https://github.com/microsoft/vswhere) … Visual Studioの位置特定用です。

----
## Visual Studio のインストールオプション

1. インストールコンポーネントの選択  
[<img src="https://user-images.githubusercontent.com/3253151/65830728-26f18600-e2ed-11e9-80d2-1013827b76d0.png" width="640">](https://user-images.githubusercontent.com/3253151/65830728-26f18600-e2ed-11e9-80d2-1013827b76d0.png)  
**C++によるデスクトップ開発** を選択して続行します。  
他のオプションはすべて「デフォルト」のまま（触らなくて）大丈夫です。
2. 詳細オプションの選択  
[<img src="https://user-images.githubusercontent.com/3253151/65830784-a2ebce00-e2ed-11e9-9b6f-27939af6072a.png" width="640">](https://user-images.githubusercontent.com/3253151/65830784-a2ebce00-e2ed-11e9-9b6f-27939af6072a.png)  
**Windows用CMakeツール** のチェックは外さないでください。  
このオプションによりCMakeとNinjaがインストールされます。
3. おすすめのオプション  
[<img src="https://user-images.githubusercontent.com/3253151/65830816-f52cef00-e2ed-11e9-967f-c429a361e156.png" width="640">](https://user-images.githubusercontent.com/3253151/65830816-f52cef00-e2ed-11e9-967f-c429a361e156.png)  
必須ではありませんが GitHub拡張 を有効にしておくと何かと便利です。

