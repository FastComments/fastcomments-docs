エントリテンプレートを開き、コメントを表示したい場所(通常はエントリ本文の後)に以下のコードを追加してください。

[inline-code-attrs-start title = 'Craft CMS エントリテンプレートスニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

`demo` はあなたのテナントIDに置き換えてください。テナントIDは [FastCommentsアカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code) に表示されています。

テンプレートが `{% extends %}` でレイアウトを継承している場合は、ページコンテンツを出力する `{% block %}` の中にコードを配置してください。Twigでは、他のテンプレートを継承するテンプレートがブロックの外でコンテンツを出力することはできません。

このスニペットでは以下のエントリプロパティを使用しています:

- `entry.id`: エントリの要素IDです。[urlId](/guide-customizations-and-configuration.html#url-id) として使用されるため、スラッグやセクションの `Entry URI Format` が変更されても、スレッドはエントリに紐付いたままになります。
- `entry.url`: エントリの完全なURLです。FastCommentsは通知メールやモデレーションページからエントリへリンクする際にこれを使用します。
- `entry.title`: エントリのタイトルです。モデレーションツールで使用できるよう、スレッドと共に保存されます。

`e('js')` フィルタは値をエスケープするため、タイトルやURL内の引用符がJavaScript文字列を壊すことはありません。

テンプレートを保存し、セクションからエントリを読み込んでください。コードを追加した場所にコメントウィジェットが表示されます。