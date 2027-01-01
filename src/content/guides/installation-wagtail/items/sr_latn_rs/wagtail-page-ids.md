Nit komentara je identifikovana Wagtail ID-om stranice, tako da nit prati zapis stranice.

- Pomeranje stranice ili promena njenog slug-a zadržava njen ID. Stranica zadržava svoje komentare.
- Kopiranje stranice kreira novu stranicu sa novim ID-om. Kopija počinje sa praznom niti, a originalna stranica zadržava svoje komentare.
- Alias stranice je odvojena stranica sa sopstvenim ID-om. Ima sopstvenu nit.

#### Prevedene stranice

U Wagtail-u je svaki prevod stranice odvojena stranica sa sopstvenim ID-om. Po defaultu, svaki prevod stoga ima sopstvenu nit komentara.

Prevodi iste stranice dele istu vrednost `translation_key`, UUID. Wagtail-ov `simple_translation` modul zadržava ovu vrednost kada kopira stranicu na drugi jezik. Da biste prikazali jednu nit komentara na svim prevodima stranice, koristite translation key kao `urlId` u `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Jedna nit za sve prevode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail daje stranici novi `translation_key` kada se stranica kopira u page explorer-u, tako da kopija i dalje ima sopstvenu nit.

Izaberite vrednost pre nego što sajt bude imao komentare. Promena `urlId` na živom sajtu čini da svaka stranica učita drugačiju nit, a komentari u postojećim nitima se više ne prikazuju.