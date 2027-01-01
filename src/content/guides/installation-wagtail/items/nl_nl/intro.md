Deze handleiding voegt de FastComments live commenting widget toe aan een Wagtail-site. De widgetcode wordt geplaatst in een Django-template dat door pagina-templates wordt ingesloten, zodat elke Wagtail-pagina zijn eigen commentaardraad krijgt.

De comments-functie die bij Wagtail wordt meegeleverd is bedoeld voor redacteuren die in de admin werken en voegt geen comments toe aan de publieke site. Zie [Wagtail Admin Comments](#wagtail-admin-comments).

Voor de installatie is toegang tot de templates van het project nodig. Voor de optionele per-page instelling is ook een wijziging van het page model en een database-migratie vereist.

Voor deze handleiding is een FastComments-account nodig. [Je kunt hier een account aanmaken.](https://fastcomments.com/auth/tenant-signup?packageId=flex)