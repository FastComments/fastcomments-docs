`mkdocs` と `readthedocs` テーマにはコメント用のテンプレートがありません。ウィジェットは、`main.html` の `content` ブロックを拡張することで追加されます。

プロジェクトのルートフォルダー(`mkdocs.yml` を含むフォルダー)に、`overrides` という名前のフォルダーを作成します。そして、`mkdocs.yml` 内でテーマの `custom_dir` として設定します:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Read the Docs テーマの場合は、`name: readthedocs` を使用してください。FastComments が各ページの完全な URL を受け取れるように、`site_url` にはサイトが公開されるアドレスを設定します。

以下の内容で `overrides/main.html` を作成します:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` は、[FastComments アカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code)に表示されるテナント ID に置き換えてください。

`{{ super() }}` はテーマの元のページコンテンツを出力し、ウィジェットはその後に配置されます。`col-md-9 offset-md-3` クラスは、ウィジェットを `mkdocs` テーマのコンテンツ列に揃えるためのものです。`readthedocs` テーマでは効果がありません。

`overrides/main.html` がすでに存在する場合は、既存のファイルに `content` ブロックを追加してください。

#### ページを選択する

ウィジェットは、front matter で `comments: true` が設定されたページに表示されます:

[inline-code-attrs-start title = 'ページの Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

`comments: false` が設定されたページを除くすべてのページにコメントを表示するには、`main.html` 内の条件を変更します:

[inline-code-attrs-start title = '全ページ用の条件'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### ダークモード

ウィジェットは、ページの読み込み時にダークなページ背景を検出します。`mkdocs` テーマで `user_color_mode_toggle` が有効になっており、訪問者がカラーモードを変更した場合、ウィジェットは次回のページ読み込み時に変更されます。即座に変更するには、[ダークモードの切り替え](/guide-customizations-and-configuration.html#has-dark-background-toggle)で説明されているウィジェットの `update` 関数を呼び出してください。