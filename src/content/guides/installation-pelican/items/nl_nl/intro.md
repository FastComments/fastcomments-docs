Deze handleiding voegt de FastComments live commenting widget toe aan de artikelen van een site gebouwd met Pelican.

Pelican genereert statische pagina's en slaat geen reacties op. Het standaardthema, `notmyidea`, heeft ingebouwde ondersteuning voor Disqus. Als je site dit gebruikt, zie dan [Disqus-reacties verwijderen](#pelican-remove-disqus).

De methode in deze handleiding gebruikt de instelling `THEME_TEMPLATES_OVERRIDES` van Pelican om het artikelsjabloon van het thema uit te breiden vanuit een map in je project. Het geïnstalleerde thema wordt niet bewerkt, dus de wijziging blijft behouden wanneer het thema wordt bijgewerkt.

Deze handleiding vereist een FastComments-account. [Je kunt hier een account aanmaken.](https://fastcomments.com/auth/tenant-signup?packageId=flex)