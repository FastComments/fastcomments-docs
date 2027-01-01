Wagtailは各ページタイプを、ページモデルの名前に基づいたテンプレートでレンダリングします。`blog`というアプリ内の`BlogPage`モデルは、モデルが別の`template`を設定しない限り、`blog/templates/blog/blog_page.html`を使用します。

コメントを表示したいページタイプのテンプレートを開き、コメントを表示したい場所にコメントテンプレートをインクルードしてください:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

このテンプレートの残りの部分は一例です。独自のマークアップを維持し、`{% include %}`行のみを追加してください。この行は`{% block %}`の中に置く必要があります。これは、別のテンプレートを継承するテンプレートでは、Djangoがブロック外のコンテンツを出力しないためです。

コメントを表示したい各ページタイプについて、この手順を繰り返してください。ページごとに1回テンプレートをインクルードします。

インクルードされたテンプレートは、ページテンプレートから`page`と`request`変数を読み取ります。Wagtailはすべてのページテンプレートで`page`を提供します。`request`変数には`django.template.context_processors.request`コンテキストプロセッサが必要で、これは`wagtail start`で作成されたプロジェクトでは有効になっています。

テンプレートの変更をデプロイし、公開済みのページを開いてください。テンプレートをインクルードした場所にコメントウィジェットが表示されます。