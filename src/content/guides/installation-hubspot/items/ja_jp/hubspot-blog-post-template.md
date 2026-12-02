`templateType: blog_post` のアノテーションが付いたテンプレートファイル(コード化されたブログ記事テンプレート)では、HubL を使用してウィジェットをレンダリングできます。この方法では `urlId` に記事の ID が設定されるため、記事の URL スラッグが変更されても値は変わりません。

デザインマネージャーでテンプレートを作成・編集するには、HubSpot の Design tools 権限が必要です。

1. HubSpot アカウントで、`Content` > `Design Manager` に移動します。アカウントに `More` メニューが表示されている場合は、`More` > `Content` > `Design Manager` に移動します。
2. ファインダーで、ブログで使用されているブログ記事テンプレートをクリックします。テンプレートがコードエディターに表示されます。
3. HubSpot コメントモジュールを出力しているブロックを見つけます。HubSpot のボイラープレートテーマでは、以下のようになっています:

[inline-code-attrs-start title = 'ブログ記事テンプレート内の HubSpot コメントモジュール'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. そのブロックを以下のスニペットに置き換えます。テンプレートにコメントブロックがない場合は、`content.post_body` を出力している要素の後にスニペットを追加します。

[inline-code-attrs-start title = 'HubSpot ブログ記事テンプレートスニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. `Preview` ドロップダウンを使用してテンプレートを確認し、`Publish changes` をクリックします。

`demo` はテナント ID に置き換えてください。テナント ID は [FastComments アカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code) で確認できます。

このスニペットでは、以下の HubL 変数を使用しています:

- `content.id`: ブログ記事の一意の ID。[urlId](/guide-customizations-and-configuration.html#url-id) として使用され、各記事が独自のスレッドを持つようになります。
- `content.absolute_url`: 記事の完全な URL。FastComments は、通知メールやモデレーションページから記事へリンクする際にこれを使用します。
- `content.name`: 記事タイトル。スレッドと共に保存され、モデレーションツールで使用されます。

`escape_js` フィルターは値をエスケープするため、タイトルや URL 内の引用符が JavaScript 文字列を壊すことはありません。

ブログ記事テンプレートが、HubSpot マーケットプレイスからインストールしたテーマなど直接編集できないテーマに属している場合、HubSpot の[子テーマのドキュメント](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes)で、子テーマを作成して親テーマのテンプレートをオーバーライドする方法が説明されています。アカウントで作成できる子テーマの数は、HubSpot のサブスクリプションによって異なります。