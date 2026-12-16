同じコードを、コメントを表示したいすべてのページにそのまま貼り付けることができます。各ページには、ページのアドレスによって識別される、それぞれ固有のコメントスレッドが割り当てられます。

Neocitiesは `.html` 拡張子なしでHTMLファイルを提供し、`/about.html` を `/about` にリダイレクトします。そのため、各ページは1つのアドレスと1つのスレッドを持ちます。

Neocitiesにはページテンプレートがないため、コードは各HTMLファイルに個別に追加する必要があります。静的サイトジェネレーターで構築してNeocitiesにアップロードするサイトであれば、ジェネレーターのレイアウトファイルにコードを一度記述するだけで済みます。

## ファイル名を変更してもスレッドを維持する

ファイルの名前変更や移動を行うと、ページのアドレスが変わります。その場合、ページには新しい空のスレッドが表示され、既存のコメントは古いアドレスに紐付いたままになります。

ファイル名に関係なくコメントをページに紐付け続けるには、固定の `urlId` を設定します:

[inline-code-attrs-start title = '固定urlIdを使用したNeocities FastCommentsコード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

各ページで異なる `urlId` を使用してください。同じ `urlId` を使用するページには、同じスレッドが表示されます。詳細については、[コメントとページ・記事の紐付けの仕組み](/guide-customizations-and-configuration.html#url-id) を参照してください。