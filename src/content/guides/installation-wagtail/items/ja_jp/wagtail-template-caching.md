コメントテンプレートはページごとに異なる `urlId` を出力します。キャッシュされたテンプレートフラグメント内に含める場合は、キャッシュキーがページを識別できるようにする必要があります。そうしないと、あるページ用にキャッシュされたフラグメントが他のページでも出力され、それらのページには最初のページのコメントが表示されてしまいます。

Wagtail の `{% wagtailpagecache %}` タグは、ページとサイトをキャッシュキーに含めます:

[inline-code-attrs-start title = 'コメントを含むキャッシュされたフラグメント'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

`{% wagtailcache %}` を使用する場合は、ページ ID を追加の引数として渡してください。例: `{% wagtailcache 500 comments page.pk %}`。

どちらの Wagtail タグも、プレビュー時にはキャッシュをスキップします。Django 独自の `{% cache %}` タグはスキップしないため、プレビューでウィジェットを含まないフラグメントがキャッシュされ、それが公開ページに出力されてしまう可能性があります。コメントテンプレートを含むフラグメントには Wagtail のタグのいずれかを使用するか、`{% include %}` の行をキャッシュされたフラグメントの外に配置してください。

コメントはブラウザが FastComments から読み込むため、キャッシュされたページやフラグメントでも、キャッシュをクリアせずに新しいコメントが表示されます。