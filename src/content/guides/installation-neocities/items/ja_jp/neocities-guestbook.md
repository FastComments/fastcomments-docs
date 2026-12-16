ゲストブックとは、訪問者が署名する単一のコメントスレッドを持つページのことです。Neocitiesでは、FastCommentsウィジェットを含む別のHTMLファイルとして作成します。

1. Neocitiesの[ダッシュボード](https://neocities.org/dashboard)で、`New File`をクリックします。
2. `guestbook.html`と入力し、`Create`をクリックします。
3. `guestbook.html`にカーソルを合わせ、`Edit`をクリックします。
4. ファイルの内容を以下のページで置き換えます。
5. `Save`をクリックします。

[inline-code-attrs-start title = 'Neocitiesゲストブックページ'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

このページはサイトの`/guestbook`で公開されます。他のページから、例えば`<a href="/guestbook">Guestbook</a>`のようにリンクを張ってください。

このコードでは3つのオプションを設定しています:

- `urlId: 'guestbook'` はスレッドに固定の識別子を与えます。ファイルの名前を変更したり移動しても、エントリーはゲストブックに紐付いたままになります。
- `defaultSortDirection: 'NF'` は最新のエントリーを先頭に表示します。
- `showLiveRightAway: true` は訪問者が署名すると、新しいエントリーをページに即座に追加します。これがない場合、新しいエントリーは「Show 2 New Comments」のようなボタンの背後に保留されます。詳細は[Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)を参照してください。

既存のページにゲストブックを追加するには、`<div>`と2つの`<script>`タグだけをそのページに貼り付けてください。

エントリーは、FastCommentsダッシュボードの[Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments)ページから管理します。新しいエントリーを承認されるまで保留するには、[How Approvals Work](/guide-moderation.html#moderation-approvals)を参照してください。

[Modern Guestbook](https://fastcomments.com/modern-guestbook)ページでは、FastCommentsのゲストブックが提供する機能について説明しており、他のウェブサイトプラットフォーム向けの同じコードも紹介されています。