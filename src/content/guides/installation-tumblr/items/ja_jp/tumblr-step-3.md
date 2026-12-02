テーマのHTMLで、閉じタグ `{/block:Posts}` を探します。Tumblrは `{block:Posts}` と `{/block:Posts}` の間の内容を各投稿ごとに一度ずつレンダリングします。以下のコードを `{/block:Posts}` の直前に貼り付けてください:

[inline-code-attrs-start title = 'Tumblr FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

FastCommentsにログインしている場合、スニペットには `demo` の代わりにあなたのテナントIDが含まれています。まだ `tenantId: 'demo'` と表示されている場合は、ログインしてこのページを再読み込みするか、`demo` をあなたのテナントIDに置き換えてください。

結果を確認するには、`Update Preview` をクリックします。完了したら、戻る矢印をクリックし、次に `Save` をクリックします。

このコードの仕組みは以下の通りです:

- `{block:PermalinkPage}` は投稿のパーマリンクページでのみその内容をレンダリングするため、複数の投稿を一覧表示するページにはウィジェットが追加されません。
- `{PostID}` は投稿の数値IDであり、`urlId` として使用されます。パーマリンクが変更されても、コメントスレッドは投稿に紐付いたままになります。
- `{JSPermalink}` は投稿のパーマリンクを引用符を含むJavaScript文字列として出力します。これは通知やモデレーションツールにおいて、投稿へのリンクとして保存されます。

ウィジェットをパーマリンクページの別の場所に配置するには、コードを `{block:Posts}` ブロック内の別の場所に移動してください。