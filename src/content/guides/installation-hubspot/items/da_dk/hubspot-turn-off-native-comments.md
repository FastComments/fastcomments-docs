HubSpot-blogkommentarer aktiveres eller deaktiveres pr. blog i blogindstillingerne. Slå dem fra, før du tilføjer FastComments, så indlæg ikke viser to kommentarformularer.

1. I din HubSpot-konto skal du klikke på indstillingsikonet i den øverste navigationslinje.
2. I venstre sidebjælke skal du gå til `Content` > `Blog`.
3. Hvis kontoen har mere end én blog, skal du vælge bloggen i rullemenuen `Current view`.
4. Klik på fanen `Comments`.
5. Slå kontakten `Turn on commenting` fra.
6. Klik på `Save`.

Redigering af blogindstillinger kræver tilladelsen Website settings i HubSpot.

HubSpot-blogindlægsskabeloner outputter det native kommentarmodul inde i en `{% if group.allow_comments %}`-blok, så den native kommentarformular renderes ikke længere, når kommentering er slået fra for bloggen.