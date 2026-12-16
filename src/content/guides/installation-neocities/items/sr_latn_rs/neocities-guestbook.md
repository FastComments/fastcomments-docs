Knjiga gostiju je stranica sa jednom nit komentara koju posetioci potpisuju. Na Neocities-u je to zaseban HTML fajl koji sadrži FastComments vidžet.

1. Na Neocities [Dashboard](https://neocities.org/dashboard), kliknite `New File`.
2. Unesite `guestbook.html` i kliknite `Create`.
3. Pređite mišem preko `guestbook.html` i kliknite `Edit`.
4. Zamenite sadržaj fajla sledećom stranicom.
5. Kliknite `Save`.

[inline-code-attrs-start title = 'Neocities stranica knjige gostiju'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Stranica je objavljena na `/guestbook` na sajtu. Linkujte je sa drugih stranica, na primer sa `<a href="/guestbook">Guestbook</a>`.

Kod postavlja tri opcije:

- `urlId: 'guestbook'` daje niti fiksni identifikator. Unosi ostaju vezani za knjigu gostiju ako se fajl preimenuje ili premešta.
- `defaultSortDirection: 'NF'` prikazuje najnovije unose prve.
- `showLiveRightAway: true` dodaje nove unose na stranicu čim posetioci potpišu. Bez toga, novi unosi se drže iza dugmeta poput "Show 2 New Comments". Pogledajte [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Da biste dodali knjigu gostiju na postojeću stranicu, nalepite samo `<div>` i dva `<script>` taga u tu stranicu.

Unosi se upravljaju sa stranice [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) FastComments kontrolne table. Da biste zadržali nove unose dok ne budu odobreni, pogledajte [How Approvals Work](/guide-moderation.html#moderation-approvals).

Stranica [Modern Guestbook](https://fastcomments.com/modern-guestbook) opisuje šta FastComments knjiga gostiju pruža i prikazuje isti kod za druge platforme za veb sajtove.