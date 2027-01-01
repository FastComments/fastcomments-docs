Deze handleiding voegt de FastComments live commenting widget toe aan de artikelen van een Document360 knowledge base site, via de custom JavaScript instelling van de site.

Een Document360 knowledge base site is een single page application. Wanneer een lezer een ander artikel opent, wordt alleen de artikelinhoud vervangen en wordt de pagina niet opnieuw geladen. De code in deze handleiding wordt uitgevoerd op Document360's `articleload` event, zodat elk artikel zijn eigen comment thread toont.

Het toevoegen van custom JavaScript vereist een gebruikersaccount met admin-level toegang tot de Knowledge base portal.

Document360 heeft ingebouwde integraties voor de Disqus en Commento comment systemen. Als een van deze is ingeschakeld, zet deze dan uit zoals beschreven in [Stap 1](#document360-turn-off-existing-comments).

Deze handleiding vereist een FastComments account. [Je kunt hier een account aanmaken.](https://fastcomments.com/auth/tenant-signup?packageId=flex)