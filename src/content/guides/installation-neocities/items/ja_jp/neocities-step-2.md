コメントセクションを設置したい場所、例えば閉じタグ `</body>` の直前に、以下のコードをファイルに貼り付けてください:

[inline-code-attrs-start title = 'Neocities FastComments コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

FastComments にログインしている場合、スニペット内の `demo` の部分にはあなたのテナント ID が含まれています。まだ `tenantId: 'demo'` と表示されている場合は、ログインしてこのページを再読み込みするか、`demo` をあなたのテナント ID に置き換えてください。

`<div>` はウィジェットが描画されるコンテナです。コメントセクションをページの別の場所に設置したい場合は、`<div>` を移動し、2つの `<script>` タグをその後ろに配置してください。