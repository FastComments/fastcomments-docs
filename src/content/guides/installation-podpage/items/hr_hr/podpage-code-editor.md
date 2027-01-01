Podpageov vizualni uređivač može prepraviti ručno napisani HTML kada se stranica sprema. Podpage opisuje `<>` prikaz izvornog koda kao prikladan za ugrađene elemente i male isječke, te nudi uređivač koda za stranice gdje HTML mora ostati točno onakav kako je napisan.

Ako widget prestane prikazivati se nakon uređivanja stranice, vizualni uređivač je možda promijenio FastComments kod. Da biste to spriječili, prebacite stranicu na uređivač koda:

1. U Podpage nadzornoj ploči idite na `Pages`, otvorite prilagođenu stranicu i kliknite `Edit Page`.
2. Kliknite `Switch to the code editor` na vrhu uređivača. Podpage sprema stranicu i ponovno je otvara u uređivaču koda.
3. Provjerite je li FastComments kod kompletan, i ako nije, zalijepite ga ponovno.
4. Kliknite `Save`.

Povratak na vizualni uređivač može uzrokovati da on prepravi ili ukloni dijelove HTML-a stranice prilikom prvog spremanja stranice.

#### Canvas stranice

Prilagođena stranica čiji je `Page Style` postavljen na `Canvas` nema stupac sa sadržajem, pa widget ispunjava punu širinu stranice. Podpage stranice učitavaju Bootstrap 4, pa widgetu može biti dana standardna širina sadržaja stavljanjem FastComments koda unutar elementa s klasom `container`:

[inline-code-attrs-start title = 'Kontejner za Canvas stranicu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Zalijepite FastComments kod ovdje -->
</div>
[inline-code-end]