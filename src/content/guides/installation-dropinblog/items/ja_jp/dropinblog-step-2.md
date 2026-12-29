スニペットエディターが開きます。コンテンツエリアの上部で `Code View` を選択し、以下のコードをコンテンツエリアに貼り付けてください:

[inline-code-attrs-start title = 'DropInBlog FastComments スマートスニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

FastComments にログインしている場合、スニペットには `demo` の代わりにあなたのテナント ID が含まれています。まだ `tenantId: 'demo'` と表示されている場合は、ログインしてこのページを再読み込みするか、`demo` をあなたのテナント ID に置き換えてください。

右側の `Snippet Name` に、`FastComments` などの名前を入力します。この名前は DropInBlog 内でのみ表示されます。`Active` はオンのままにしておいてください。

<div class="screenshot white-bg">
    <div class="title">スニペットエディター内の FastComments コード</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="DropInBlog スマートスニペットエディターの Code View に貼り付けられた FastComments コード" />
</div>

スニペットを保存すると、エディターがコードを再フォーマットし、`<div>` 内に `<br>` を追加します。これはコメントセクションには影響しません。