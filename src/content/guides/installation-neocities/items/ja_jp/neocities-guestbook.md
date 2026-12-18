ゲストブックとは、訪問者が署名する単一のコメントスレッドを持つページのことです。Neocitiesでは、FastCommentsウィジェットを含む別のHTMLファイルとして作成します。

1. Neocitiesの[Dashboard](https://neocities.org/dashboard)で、`New File`をクリックします。
2. `guestbook.html`と入力し、`Create`をクリックします。
3. `guestbook.html`にカーソルを合わせ、`Edit`をクリックします。
4. ファイルの内容を以下のページで置き換えます。
5. `Save`をクリックします。

[inline-code-attrs-start title = 'Neocities ゲストブックページ'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

このページはサイトの`/guestbook`で公開されます。他のページからリンクを張ってください。例えば`<a href="/guestbook">Guestbook</a>`のようにします。

このコードでは2つのオプションを設定しています:

- `defaultSortDirection: 'NF'`は、新しいエントリを先頭に表示します。
- `showLiveRightAway: true`は、訪問者が署名すると新しいエントリをページに追加します。これがない場合、新しいエントリは「Show 2 New Comments」のようなボタンの背後に保留されます。詳細は[Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)を参照してください。

既存のページにゲストブックを追加するには、`<div>`と2つの`<script>`タグだけをそのページに貼り付けてください。

エントリはFastCommentsダッシュボードの[Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments)ページから管理します。新しいエントリを承認されるまで保留するには、[How Approvals Work](/guide-moderation.html#moderation-approvals)を参照してください。

[Modern Guestbook](https://fastcomments.com/modern-guestbook)ページでは、FastCommentsのゲストブックが提供する機能について説明しており、他のウェブサイトプラットフォーム向けの同じコードも紹介されています。