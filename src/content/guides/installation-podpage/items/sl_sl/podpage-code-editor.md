Vizualni urejevalnik Podpage lahko ob shranjevanju strani prepiše ročno napisan HTML. Podpage opisuje pogled vira `<>` kot primeren za vdelave in majhne odseke kode, za strani, kjer mora HTML ostati točno tak, kot je bil napisan, pa ponuja urejevalnik kode.

Če pripomoček po urejanju strani preneha biti prikazan, je vizualni urejevalnik morda spremenil kodo FastComments. Da bi temu preprečili, preklopite stran v urejevalnik kode:

1. V nadzorni plošči Podpage pojdite na `Pages`, odprite stran po meri in kliknite `Edit Page`.
2. Kliknite `Switch to the code editor` na vrhu urejevalnika. Podpage shrani stran in jo ponovno odpre v urejevalniku kode.
3. Preverite, ali je koda FastComments popolna, in če ni, jo znova prilepite.
4. Kliknite `Save`.

Preklop nazaj na vizualni urejevalnik lahko ob prvem shranjevanju strani povzroči, da ta prepiše ali odstrani dele HTML strani.

#### Strani Canvas

Stran po meri z nastavitvijo `Page Style` na `Canvas` nima stolpca z vsebino, zato pripomoček zapolni celotno širino strani. Strani Podpage nalagajo Bootstrap 4, zato lahko pripomočku dodelite standardno širino vsebine, tako da kodo FastComments umestite v element z razredom `container`:

[inline-code-attrs-start title = 'Vsebnik za stran Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Paste the FastComments code here -->
</div>
[inline-code-end]