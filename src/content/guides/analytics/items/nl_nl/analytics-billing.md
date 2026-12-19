Alle metrieken waarvoor je mogelijk wordt beperkt (rate limited) of gefactureerd, worden gerapporteerd op de [Factureringsanalysepagina](https://fastcomments.com/auth/my-account/analytics/billing).

Enkele voorbeelden van bijgehouden metrieken:

- Paginaladingen (voor de huidige maand)
- API-credits (voor de huidige maand)
- Opgeslagen nieuwe reacties (voor de huidige maand)
- Tenant-gebruikers
- SSO-gebruikers (gewone SSO-gebruikers zonder admin/moderator-rechten)
- SSO-admins (SSO-gebruikers met de vlaggen `isAccountOwner` of `isAdminAdmin` - apart gefactureerd van gewone SSO-gebruikers)
- SSO-moderators (SSO-gebruikers met de vlag `isCommentModeratorAdmin` - apart gefactureerd van gewone SSO-gebruikers)
- Moderators
- Domeinen

Voor de vaste abonnementen (`Creators` en `Pro`, en `Mini`, `Plus` en `Business` voor accounts die deze hebben), dienen deze metrieken slechts als richtlijn om te weten of je dicht bij de limieten van je account zit of deze hebt bereikt.

Voor het `Flex`-abonnement toont deze pagina een kostenoverzicht van het huidige gebruik voor de **volgende** factuur. Zo is het eenvoudig om te begrijpen hoe je gefactureerd wordt voordat het gebeurt. Eerdere facturen kun je bekijken in [Facturatiegeschiedenis](https://fastcomments.com/auth/my-account/billing-history). Hoe elke regel wordt geteld en wanneer de factuur wordt afgeschreven, wordt uitgelegd in de [Factureringsgids](/guide-billing.html#how-flex-usage-is-measured).

De metrieken `Page Loads`, `API Credits` en `New Comments Stored` kunnen tot één minuut verouderd zijn. De andere metrieken zijn realtime.

Deze informatie wordt maandelijks opgeslagen gedurende één jaar, of totdat je je tenant verwijdert, voor historische doeleinden, maar de UI toont alleen de huidige periode.