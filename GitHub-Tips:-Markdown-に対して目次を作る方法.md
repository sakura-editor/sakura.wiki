Visual Studio Code の [Markdown TOC](https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc) 
プラグインを使うと簡単に目次を作成、更新できる。

## 手順

- Visual Studio Code を起動して、「表示」→ 「拡張機能」を選ぶ
- テキストボックスに 「markdown」と入力し、黄色の部分をクリックしてインストールする
    - ![1-install-markdown-toc](https://user-images.githubusercontent.com/5567450/42729244-19961242-880c-11e8-9ca1-aeb281317bc3.png)
- 「再読み込み」を選ぶ
    - ![2-install-markdown-toc](https://user-images.githubusercontent.com/5567450/42729246-1dc104f8-880c-11e8-93b9-3eeda25656a9.png)
- 目次を挿入したい場所で右クリックして、「Markdown TOC: Insert/Update」を選ぶ
    - ![3-insert-toc](https://user-images.githubusercontent.com/5567450/42729247-20c913c0-880c-11e8-9136-c3b51dead39c.png)
- 以下のような画面になる
    - ![4-after-toc](https://user-images.githubusercontent.com/5567450/42729248-237aab92-880c-11e8-9cde-905872c2eab7.png)
- 黄色のプレビューボタンを押す
    - ![5-preview](https://user-images.githubusercontent.com/5567450/42729249-2560ae2a-880c-11e8-8aed-785672a80614.png)
- 以下のような画面でプレビューを確認できる
    - ![6-preview](https://user-images.githubusercontent.com/5567450/42729251-27d8eb72-880c-11e8-8401-157926bcfdf9.png)

## 参考

https://qiita.com/bj1024/items/16ec641dc88f74028192

## 注意

VSCodeのバージョン1.29.1だと、Markdown TOCで目次つくると、
autoって文字がごちゃて入ってきて目次がきれいに作れない問題が発生します。
https://github.com/sakura-editor/management-forum/issues/55

以下で回避策(workaround)が提示されています。

https://github.com/AlanWalk/markdown-toc/issues/65#issuecomment-438500104
