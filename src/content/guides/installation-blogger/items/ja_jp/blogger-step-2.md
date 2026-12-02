テーマのコード内で `<data:post.body/>` タグを見つけてください。Blogger はこのタグを各投稿のコンテンツに置き換えます。その直後に以下のコードを貼り付けてください:

[inline-code-attrs-start title = 'Blogger FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

FastComments にログインしている場合、スニペットには `demo` の代わりにあなたのテナント ID が含まれています。`tenantId: 'demo'` と表示されたままの場合は、ログインしてこのページを再読み込みするか、`demo` をあなたのテナント ID に置き換えてください。

`Save` をクリックしてテーマを保存します。

このコードの動作は以下の通りです:

- `<b:if cond='data:blog.pageType == "item"'>` はウィジェットを個別投稿ページに限定します。Blogger は投稿ページに対して `item`、ホームページに対して `index`、アーカイブページに対して `archive` のページタイプを報告するため、複数の投稿を一覧表示するページではウィジェットは表示されません。
- `expr:` 属性は投稿 ID、パーマリンク、タイトルをコンテナ要素に書き込みます。`data:post.id` は数値の投稿 ID であり、`urlId` として使用されるため、パーマリンクが変更されてもコメントスレッドは投稿に紐付いたままになります。`data:post.url` は通知やモデレーションツール内で投稿へのリンクとして保存されます。
- Blogger のテーマは XML ドキュメントです。`//<![CDATA[` と `//]]>` の行はスクリプトを文字データとしてマークし、テーマパーサーがそれをマークアップとして解釈しないようにします。

テーマに `<data:post.body/>` が複数含まれている場合は、いずれか 1 つの後にのみコードを追加してください。ウィジェットはページ上で id `fastcomments-widget` を持つ最初の要素に表示されます。

公開済みの投稿を開き、投稿コンテンツの下にコメントウィジェットが表示されることを確認してください。