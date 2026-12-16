Knjiga gostov je stran z eno samo nitjo komentarjev, ki jo obiskovalci podpišejo. Na Neocities je to ločena datoteka HTML, ki vsebuje pripomoček FastComments.

1. Na [Nadzorni plošči](https://neocities.org/dashboard) Neocities kliknite `New File`.
2. Vnesite `guestbook.html` in kliknite `Create`.
3. Postavite kazalec nad `guestbook.html` in kliknite `Edit`.
4. Zamenjajte vsebino datoteke s spodnjo stranjo.
5. Kliknite `Save`.

[inline-code-attrs-start title = 'Stran knjige gostov na Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Stran je objavljena na naslovu `/guestbook` na spletnem mestu. Povezavo nanjo dodajte z drugih strani, na primer z `<a href="/guestbook">Guestbook</a>`.

Koda nastavi tri možnosti:

- `urlId: 'guestbook'` daje niti fiksni identifikator. Vpisi ostanejo povezani s knjigo gostov, tudi če je datoteka preimenovana ali premaknjena.
- `defaultSortDirection: 'NF'` prikaže najnovejše vpise najprej.
- `showLiveRightAway: true` doda nove vpise na stran, ko jih obiskovalci podpišejo. Brez tega so novi vpisi skriti za gumbom, kot je "Show 2 New Comments". Glejte [Prikaz živih komentarjev takoj](/guide-customizations-and-configuration.html#show-live-right-away).

Če želite dodati knjigo gostov na obstoječo stran, prilepite samo `<div>` in dve oznaki `<script>` na to stran.

Vpisi se upravljajo na strani [Urejanje komentarjev](https://fastcomments.com/auth/my-account/moderate-comments) nadzorne plošče FastComments. Če želite nove vpise zadržati do odobritve, glejte [Kako delujejo odobritve](/guide-moderation.html#moderation-approvals).

Stran [Sodobna knjiga gostov](https://fastcomments.com/modern-guestbook) opisuje, kaj ponuja knjiga gostov FastComments, in prikazuje isto kodo za druge platforme spletnih mest.