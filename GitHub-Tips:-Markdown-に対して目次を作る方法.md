Visual Studio Code の [Auto Markdown TOC](https://marketplace.visualstudio.com/items?itemName=huntertran.auto-markdown-toc) 
プラグインを使うと簡単に目次を作成、更新できる。

- 紹介するプラグインを [Markdown TOC](https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc) → [Auto Markdown TOC](https://marketplace.visualstudio.com/items?itemName=huntertran.auto-markdown-toc)  に変更 (2019/07/20)
- 古いプラグインに関する情報は [こちら](https://github.com/sakura-editor/sakura/wiki/GitHub-Tips:-Markdown-%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E7%9B%AE%E6%AC%A1%E3%82%92%E4%BD%9C%E3%82%8B%E6%96%B9%E6%B3%95/dee100bbeda0b4d5478241656303bc3a192a4c6d) を参照
- 古いプラグインの場合 [VSCodeのバージョン1.29.1 以降で TOC がうまく作れない不具合](https://github.com/sakura-editor/sakura/wiki/GitHub-Tips:-Markdown-%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E7%9B%AE%E6%AC%A1%E3%82%92%E4%BD%9C%E3%82%8B%E6%96%B9%E6%B3%95/dee100bbeda0b4d5478241656303bc3a192a4c6d#%E4%B8%8D%E5%85%B7%E5%90%88%E6%83%85%E5%A0%B1) があります
- 参考 https://github.com/sakura-editor/management-forum/issues/55

## メモ

- もともと [Markdown TOC](https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc) をここで紹介していたが、 VSCodeのバージョン1.29.1 以降のバージョンで auto って文字がごちゃて入ってきて目次がきれいに作れない問題が発生します。
https://github.com/sakura-editor/management-forum/issues/55
- [Workaround](https://github.com/AlanWalk/markdown-toc/issues/65#issuecomment-438500104) が提示されているのですが、一向に [Markdown TOC](https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc) 側での [根本対策](https://github.com/AlanWalk/markdown-toc/pull/72) がマージされなかった。
- https://github.com/AlanWalk/markdown-toc/issues/65#issuecomment-513427063 のコメントで上記 fork したプラグインの情報が載っていたのでここのページで紹介する。

## 手順

- Visual Studio Code を起動して、「表示」→ 「拡張機能」を選ぶ
- テキストボックスに 「Hunter」(作者の名前です)と入力して検索し、`Install` ボタンをクリックしてインストールする (あるいは [Auto Markdown TOC](https://marketplace.visualstudio.com/items?itemName=huntertran.auto-markdown-toc) からプラグインをダウンロードしてインストールも可)
    - ![1-install-markdown-toc](https://user-images.githubusercontent.com/5567450/61573889-148aed00-aaf1-11e9-8ae5-34e3216d5483.png)
- 必要に応じて「Reload」(日本語設定だと「再読み込み」)を選ぶ
- 目次を挿入したい場所で右クリックして、「Markdown TOC: Insert/Update」を選ぶ
    - ![3-insert-toc](https://user-images.githubusercontent.com/5567450/61573992-b7903680-aaf2-11e9-8c9d-d7f7d3d60345.png)
- 以下のような画面になる
    - ![4-after-toc](https://user-images.githubusercontent.com/5567450/61573994-ba8b2700-aaf2-11e9-8102-50a08e1f63a2.png)
- 黄色のプレビューボタンを押す
    - ![5-preview](https://user-images.githubusercontent.com/5567450/61574004-f7571e00-aaf2-11e9-90c1-3f79293a1755.png)
- 以下のような画面でプレビューを確認できる
    - ![6-preview](https://user-images.githubusercontent.com/5567450/61573995-bd861780-aaf2-11e9-823a-5c8031257269.png)
