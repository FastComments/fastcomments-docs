Knjiga gostov je stran z eno samo nitjo komentarjev, ki jo obiskovalci podpišejo. Na Neocities je to ločena datoteka HTML, ki vsebuje pripomoček FastComments.

1. Na [Nadzorni plošči](https://neocities.org/dashboard) Neocities kliknite `New File`.
2. Vnesite `guestbook.html` in kliknite `Create`.
3. Premaknite kazalec nad `guestbook.html` in kliknite `Edit`.
4. Zamenjajte vsebino datoteke z naslednjo stranjo.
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
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Stran je objavljena na naslovu `/guestbook` na spletnem mestu. Povežite se nanjo z drugih strani, na primer z `<a href="/guestbook">Guestbook</a>`.

Koda nastavi dve možnosti:

- `defaultSortDirection: 'NF'` prikaže najnovejše vnose najprej.
- `showLiveRightAway: true` doda nove vnose na stran, ko jih obiskovalci podpišejo. Brez tega so novi vnosi shranjeni za gumbom, kot je "Show 2 New Comments". Glejte [Prikaži komentarje v žilu takoj](/guide-customizations-and-configuration.html#show-live-right-away).

Če želite dodati knjigo gostov na obstoječo stran, prilepite samo `<div>` in dve oznaki `<script>` na to stran.

Vnosi se upravljajo na strani [Upravljanje komentarjev](https://fastcomments.com/auth/my-account/moderate-comments) nadzorne plošče FastComments. Če želite zadržati nove vnose do odobritve, glejte [Kako delujejo odobritve](/guide-moderation.html#moderation-approvals).

Stran [Sodobna knjiga gostov](https://fastcomments.com/modern-guestbook) opisuje, kaj ponuja knjiga gostov FastComments, in prikazuje isto kodo za druge spletne platforme.