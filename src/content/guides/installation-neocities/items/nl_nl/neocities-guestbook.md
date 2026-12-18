Een gastenboek is een pagina met één commentaardraad die bezoekers ondertekenen. Op Neocities is het een apart HTML-bestand dat de FastComments-widget bevat.

1. Klik op het Neocities [Dashboard](https://neocities.org/dashboard) op `New File`.
2. Voer `guestbook.html` in en klik op `Create`.
3. Beweeg over `guestbook.html` en klik op `Edit`.
4. Vervang de inhoud van het bestand door de volgende pagina.
5. Klik op `Save`.

[inline-code-attrs-start title = 'Neocities Gastenboek Pagina'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

De pagina wordt gepubliceerd op `/guestbook` op de site. Link ernaar vanaf de andere pagina's, bijvoorbeeld met `<a href="/guestbook">Guestbook</a>`.

De code stelt twee opties in:

- `defaultSortDirection: 'NF'` toont de nieuwste items eerst.
- `showLiveRightAway: true` voegt nieuwe items direct aan de pagina toe wanneer bezoekers tekenen. Zonder dit worden nieuwe items achter een knop gehouden, zoals "Show 2 New Comments". Zie [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Om het gastenboek aan een bestaande pagina toe te voegen, plak je alleen de `<div>` en de twee `<script>` tags in die pagina.

Items worden beheerd vanaf de [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) pagina van het FastComments dashboard. Om nieuwe items vast te houden tot ze zijn goedgekeurd, zie [How Approvals Work](/guide-moderation.html#moderation-approvals).

De [Modern Guestbook](https://fastcomments.com/modern-guestbook) pagina beschrijft wat een FastComments gastenboek biedt en toont dezelfde code voor andere websiteplatforms.