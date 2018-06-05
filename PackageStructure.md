パッケージ構造メモ。

## インストーラにより構築されるファイル構造
sakura_install2-2-0-1.exe にて確認。

```
C:/Program Files/sakura/
  sakura.exe          … 本体
  sakura.exe.manifest … 本体マニフェスト
  sakura.ini          … 設定ファイル (インストーラにより初期値設定)

  unins000.exe    … アンインストーラ (インストーラが設置)
  unins000.dat    … アンインストーラ用データ (インストーラが設置)

  bregonig.dll    … Onigmo (Oniguruma-mod)
  bsd_license.txt … Onigmo のライセンス情報

  sakura.chm      … ヘルプファイル本体
  macro.chm       … ヘルプ内マクロリファレンス (sakura.chm から参照が張られている)
  plugin.chm      … ヘルプ内プラグイン開発ガイド (sakura.chm から参照が張られている)

  keyword/
    *.col
    *.dic
    *.hkn
    *.khp
    *.kwd
    *.otl
    *.rkw
    *.rl
    *.rule
    *.txt
```
