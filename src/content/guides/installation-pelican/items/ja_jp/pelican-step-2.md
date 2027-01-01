以下のコードを `theme_overrides/article.html` にコピーしてください:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` を、[FastCommentsアカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code)に表示されているテナントIDに置き換えてください。

アカウントがEUリージョンにある場合は、スクリプトのアドレスを `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` に変更し、設定オブジェクトに `region: 'eu'` を追加してください。

このテンプレートの動作は以下の通りです:

- `{% extends "!theme/article.html" %}` は、アクティブなテーマの記事テンプレートを継承します。`{{ super() }}` がテーマの元の記事を出力し、その後にウィジェットが配置されます。
- `{% if %}` の条件により、下書きや[コメントを無効にした](#pelican-disable-per-article)記事は除外されます。
- `urlId` は記事のコメントスレッドを識別します。記事のスラッグが設定されます。[スラッグと翻訳](#pelican-slugs-and-translations)を参照してください。
- `url` は記事の完全なURLで、FastCommentsは通知メールやモデレーションページのリンクに使用します。`SITEURL` が完全なアドレスである場合にのみ含まれます。
- `tojson` フィルターは各値を引用符で囲まれエスケープされたJavaScript文字列として出力するため、前後に引用符を追加しないでください。
- `body` クラスにより、`notmyidea` テーマでウィジェットがコンテンツ列の幅になります。

#### 構造が異なるテーマの場合

このコードは、テーマの `article.html` が `content` という名前のブロックを定義していることを必要とします。同梱の `notmyidea` テーマと `simple` テーマはそのようになっています。ウィジェットが表示されない場合は、テーマの `article.html` を開き、記事を含むブロックの名前を使用してください。

テーマに独自の `article.html` がない場合、Pelicanは `simple` テーマのものを使用します。その場合は、最初の行を `{% extends "!simple/article.html" %}` に変更してください。