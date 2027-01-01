Denne guide tilføjer FastComments live kommentar-widget til en Wagtail-side. Widget-koden placeres i en Django-skabelon, som sideskabeloner inkluderer, så hver Wagtail-side får sin egen kommentartråd.

Kommentarfunktionen, der følger med Wagtail, er til redaktører, der arbejder i admin, og tilføjer ikke kommentarer til det offentlige websted. Se [Wagtail Admin Comments](#wagtail-admin-comments).

Installation kræver adgang til projektets skabeloner. Den valgfrie indstilling pr. side kræver også en ændring af sidemodellen og en databasemigrering.

Denne guide kræver en FastComments-konto. [Du kan oprette en konto her.](https://fastcomments.com/auth/tenant-signup?packageId=flex)