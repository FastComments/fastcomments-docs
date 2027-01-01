Nit komentara identificirana je Wagtail ID-om stranice, pa nit slijedi zapis stranice.

- Premještanje stranice ili promjena njezinog sluga zadržava njezin ID. Stranica zadržava svoje komentare.
- Kopiranje stranice stvara novu stranicu s novim ID-om. Kopija počinje s praznom niti, a izvorna stranica zadržava svoje komentare.
- Alias stranice je zasebna stranica sa svojim ID-om. Ima svoju nit.

#### Prevedene stranice

U Wagtailu je svaki prijevod stranice zasebna stranica sa svojim ID-om. Prema zadanim postavkama, svaki prijevod stoga ima svoju nit komentara.

Prijevodi iste stranice dijele istu vrijednost `translation_key`, UUID. Wagtailov modul `simple_translation` zadržava ovu vrijednost kada kopira stranicu na drugi jezik. Za prikaz jedne niti komentara na svim prijevodima stranice, koristite ključ prijevoda kao `urlId` u `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Jedna nit za sve prijevode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail daje stranici novi `translation_key` kada se stranica kopira u pregledniku stranica, pa kopija i dalje ima svoju nit.

Odaberite vrijednost prije nego što stranica ima komentare. Promjena `urlId` na živoj stranici čini da svako učitavanje stranice prikazuje drugu nit, a komentari u postojećim nitima više se ne prikazuju.