複数のセクションが同じレイアウトテンプレートを共有している場合、各エントリテンプレートではなくレイアウトに一度だけウィジェットを追加できます。レイアウトはエントリに属さないテンプレートに対してもレンダリングされるため、`entry` 変数のチェックでコードを囲んでください:

[inline-code-attrs-start title = 'Craft CMS レイアウトスニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft は、エントリの URL へのリクエストをレンダリングする際に `entry` 変数を提供します。これには、シングルとして構築されたホームページなどのシングルセクションのエントリも含まれるため、それらのページでもウィジェットが表示されます。コメントを特定のセクションに限定したい場合は、代わりに [ウィジェットをエントリテンプレートに追加する](#craft-cms-add-widget) の説明に従って、それらのセクションのテンプレートにウィジェットを追加してください。

`{% set %}` を使用して `entry` という名前の独自の変数を割り当てるテンプレートも、このチェックを通過します。

ウィジェットが同じページで二重に出力されないよう、この方法とセクションごとの方法のどちらか一方のみを使用してください。