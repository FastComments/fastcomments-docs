Księga gości to strona z pojedynczym wątkiem komentarzy, który odwiedzający podpisują. Na Neocities jest to osobny plik HTML zawierający widżet FastComments.

1. Na [pulpicie](https://neocities.org/dashboard) Neocities kliknij `New File`.
2. Wpisz `guestbook.html` i kliknij `Create`.
3. Najedź na `guestbook.html` i kliknij `Edit`.
4. Zastąp zawartość pliku poniższą stroną.
5. Kliknij `Save`.

[inline-code-attrs-start title = 'Strona księgi gości Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Strona jest publikowana pod adresem `/guestbook` w witrynie. Dodaj do niej link z innych stron, na przykład za pomocą `<a href="/guestbook">Guestbook</a>`.

Kod ustawia trzy opcje:

- `urlId: 'guestbook'` nadaje wątkowi stały identyfikator. Wpisy pozostają przypisane do księgi gości nawet po zmianie nazwy lub przeniesieniu pliku.
- `defaultSortDirection: 'NF'` wyświetla najnowsze wpisy na początku.
- `showLiveRightAway: true` dodaje nowe wpisy do strony w momencie, gdy odwiedzający je podpisują. Bez tego nowe wpisy są ukryte za przyciskiem, takim jak "Show 2 New Comments". Zobacz [Pokazywanie nowych komentarzy na żywo](/guide-customizations-and-configuration.html#show-live-right-away).

Aby dodać księgę gości do istniejącej strony, wklej do niej tylko `<div>` oraz dwa znaczniki `<script>`.

Wpisy są zarządzane ze strony [Moderowanie komentarzy](https://fastcomments.com/auth/my-account/moderate-comments) pulpitu FastComments. Aby wstrzymywać nowe wpisy do czasu ich zatwierdzenia, zobacz [Jak działają zatwierdzenia](/guide-moderation.html#moderation-approvals).

Strona [Nowoczesna księga gości](https://fastcomments.com/modern-guestbook) opisuje, co zapewnia księga gości FastComments, i pokazuje ten sam kod dla innych platform internetowych.