Vizuelni editor Podpage-a može prepraviti ručno napisan HTML kada se stranica sačuva. Podpage opisuje `<>` prikaz izvornog koda kao pogodan za ugrađene elemente i male isečke, i pruža code editor za stranice gde HTML mora ostati tačno onakav kakav je napisan.

Ako vidget prestane da se pojavljuje nakon što je stranica izmenjena, vizuelni editor je možda promenio FastComments kod. Da biste to sprečili, prebacite stranicu na code editor:

1. U Podpage kontrolnoj tabli, idite na `Pages`, otvorite prilagođenu stranicu i kliknite `Edit Page`.
2. Kliknite `Switch to the code editor` na vrhu editora. Podpage čuva stranicu i ponovo je otvara u code editor-u.
3. Proverite da li je FastComments kod kompletan, i ako nije, nalepite ga ponovo.
4. Kliknite `Save`.

Povratak na vizuelni editor može prilikom prvog čuvanja stranice izazvati njegovo prepravljanje ili uklanjanje delova HTML-a stranice.

#### Canvas stranice

Prilagođena stranica čiji je `Page Style` postavljen na `Canvas` nema kolonu sa sadržajem, pa vidget popunjava punu širinu stranice. Podpage stranice učitavaju Bootstrap 4, pa vidgetu može biti davana standardna širina sadržaja stavljanjem FastComments koda unutar elementa sa `container` klasom:

[inline-code-attrs-start title = 'Kontejner za Canvas stranicu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Nalepite FastComments kod ovde -->
</div>
[inline-code-end]