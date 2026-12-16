En gæstebog er en side med en enkelt kommentartråd, som besøgende skriver under. På Neocities er det en separat HTML-fil, der indeholder FastComments-widgetten.

1. På Neocities-[Dashboardet](https://neocities.org/dashboard) skal du klikke på `New File`.
2. Indtast `guestbook.html` og klik på `Create`.
3. Hold musen over `guestbook.html` og klik på `Edit`.
4. Erstat indholdet af filen med følgende side.
5. Klik på `Save`.

[inline-code-attrs-start title = 'Neocities Gæstebogsside'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Siden publiceres på `/guestbook` på webstedet. Link til den fra de andre sider, for eksempel med `<a href="/guestbook">Guestbook</a>`.

Koden sætter tre indstillinger:

- `urlId: 'guestbook'` giver tråden en fast identifikator. Indlæggene forbliver knyttet til gæstebogen, hvis filen omdøbes eller flyttes.
- `defaultSortDirection: 'NF'` viser de nyeste indlæg først.
- `showLiveRightAway: true` tilføjer nye indlæg til siden, efterhånden som besøgende skriver under. Uden denne indstilling holdes nye indlæg tilbage bag en knap som f.eks. "Show 2 New Comments". Se [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

For at tilføje gæstebogen til en eksisterende side skal du indsætte kun `<div>`-elementet og de to `<script>`-tags på den side.

Indlæg administreres fra siden [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) i FastComments-dashboardet. For at holde nye indlæg tilbage, indtil de er godkendt, se [How Approvals Work](/guide-moderation.html#moderation-approvals).

Siden [Modern Guestbook](https://fastcomments.com/modern-guestbook) beskriver, hvad en FastComments-gæstebog tilbyder, og viser den samme kode til andre webplatforme.