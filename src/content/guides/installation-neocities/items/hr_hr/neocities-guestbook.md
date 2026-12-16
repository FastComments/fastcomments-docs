Guestbook je stranica s jednom nit komentara koju posjetitelji potpisuju. Na Neocitiesu to je zasebna HTML datoteka koja sadrži FastComments widget.

1. Na Neocities [Dashboardu](https://neocities.org/dashboard) kliknite `New File`.
2. Unesite `guestbook.html` i kliknite `Create`.
3. Zadržite pokazivač iznad `guestbook.html` i kliknite `Edit`.
4. Zamijenite sadržaj datoteke sljedećom stranicom.
5. Kliknite `Save`.

[inline-code-attrs-start title = 'Neocities Guestbook stranica'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Stranica je objavljena na `/guestbook` na web-lokaciji. Povežite je s ostalim stranicama, na primjer pomoću `<a href="/guestbook">Guestbook</a>`.

Kod postavlja tri opcije:

- `urlId: 'guestbook'` daje niti fiksni identifikator. Unosi ostaju povezani s guestbookom ako se datoteka preimenuje ili premjesti.
- `defaultSortDirection: 'NF'` prikazuje najnovije unose prve.
- `showLiveRightAway: true` dodaje nove unose na stranicu čim posjetitelji potpišu. Bez toga novi unosi drže se iza gumba poput "Show 2 New Comments". Pogledajte [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Za dodavanje guestbooka na postojeću stranicu, zalijepite samo `<div>` i dva `<script>` taga u tu stranicu.

Unosi se upravljaju sa stranice [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) u FastComments nadzornoj ploči. Za držanje novih unosa dok se ne odobre, pogledajte [How Approvals Work](/guide-moderation.html#moderation-approvals).

Stranica [Modern Guestbook](https://fastcomments.com/modern-guestbook) opisuje što FastComments guestbook pruža i prikazuje isti kod za druge platforme web-lokacija.