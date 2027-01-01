複数のページタイプで使えるように、ウィジェットのコードのみを含むテンプレートを作成します。`wagtail start mysite` で作成したプロジェクトでは、プロジェクト全体のテンプレートは `mysite/templates/` にあります。以下の内容で `mysite/templates/includes/fastcomments.html` を作成してください:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

`demo` をあなたのテナントIDに置き換えてください。テナントIDは [FastCommentsアカウント内のコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code) に表示されています。

FastCommentsアカウントがEUリージョンにある場合は、スクリプトを `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` から読み込み、設定オブジェクトに `region: 'eu'` を追加してください。

#### テンプレート内の値

- `page.pk` はページのIDです。コメントスレッドを識別する [urlId](/guide-customizations-and-configuration.html#url-id) として使用されます。スレッドはページのスラッグが変更されてもページに紐付いたままです。
- `fullpageurl` はページの絶対URLを出力します。FastCommentsはこれを通知メールやモデレーションリンクで使用します。
- `page.title` はスレッドと共に保存され、モデレーションツールで使用されます。

`stringformat:"s"` フィルターは数値フォーマットなしでIDを出力します。Djangoの `USE_THOUSAND_SEPARATOR` 設定が有効な場合、`{{ page.pk }}` は `1,234` のように表示されることがあり、それによりスレッドの識別情報が変わってしまいます。`escapejs` フィルターは引用符などの文字をエスケープするため、タイトルやURLがJavaScriptの文字列を壊すことはありません。

#### サイトのホスト名

Wagtailはサイトレコードの `Hostname` と `Port` から絶対URLを構築します。サイトレコードはWagtail管理画面の `Settings` → `Sites` で編集できます。新規のWagtailプロジェクトにはホスト名 `localhost` のサイトレコードが存在します。ホスト名をあなたのドメインに設定し、サイトがHTTPSを使用している場合はポートを `443` に設定してください。それ以外のポートでは、Wagtailは `http://` で始まるURLを生成します。

どのサイトレコードにも属さないページについては、WagtailはURLを返しません。その場合、テンプレートは `url` を出力しません。

#### プレビュー

エディターがページをプレビューすると、Wagtailは `request.is_preview` を true に設定します。テンプレートはプレビュー時にはウィジェットを出力しません。まだ保存されていない新規ページにはIDがないため、そのプレビューには読み込むスレッドが存在しません。ウィジェットの確認には公開済みのページを使用してください。