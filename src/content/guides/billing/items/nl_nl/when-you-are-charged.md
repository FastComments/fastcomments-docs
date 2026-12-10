Wat er van je kaart wordt afgeschreven, en wanneer, hangt af van het soort abonnement dat je hebt.

### Vaste abonnementen

Als je een `Mini`-, `Plus`- of `Business`-abonnement start, wordt de eerste maand of het eerste jaar direct in de browser afgerekend wanneer je op `Pay Now & Start Subscription` klikt. Als je bank je vraagt de betaling te bevestigen, voltooi dan de controle in het venster dat opent. Het abonnement start pas zodra de betaling is verwerkt.

Daarna wordt het abonnement op dezelfde dag van elke maand verlengd, of van elk jaar als je voor `Pay Annually` hebt gekozen, gerekend vanaf de dag van inschrijving. De verlenging wordt automatisch van de kaart op bestand afgeschreven en de factuur wordt naar je facturatie-e-mailadres gestuurd. Er is geen actie nodig.

Jaarbasis is 15% goedkoper dan maandelijks. Flex kan niet jaarlijks worden afgerekend.

### Flex

Flex wordt achteraf afgerekend: je gebruikt de dienst tijdens een kalendermaand, en de factuur voor die maand wordt op de laatste dag van de maand (UTC) aangemaakt en direct van je kaart afgeschreven. De factuurdatum is altijd de laatste dag van de maand en kan niet worden gewijzigd.

De factuur heeft alleen betrekking op die kalendermaand. Gebruik in de kalendermaand waarin je je aanmeldde wordt nooit gefactureerd, dus je eerste factuur is vroegst aan het einde van de maand na je aanmelding.

Als je gebruik onder het Flex-minimum blijft, zorgt een regel met `FastComments Flex. (minimum ... /mo)` ervoor dat de factuur wordt aangevuld tot het minimumbedrag. Het huidige minimum wordt getoond op je [Billing Info](https://fastcomments.com/auth/my-account/billing-info)-pagina en op de [prijspagina](https://fastcomments.com/traffic-pricing).

Je kunt op elk moment zien wat de volgende factuur wordt. Het `Next Invoice Amount` staat op de [Billing Info](https://fastcomments.com/auth/my-account/billing-info)-pagina, en de volledige uitsplitsing per regel staat op de [Billing Analytics](https://fastcomments.com/auth/my-account/analytics/billing)-pagina. Wat er wordt meegeteld, wordt behandeld in [How Flex Usage Is Measured](#how-flex-usage-is-measured).

### Een kaart opslaan brengt niets in rekening

Zodra je facturatie is ingesteld, wordt er bij het opslaan of bijwerken van een kaart zonder planwijziging nooit iets afgerekend, tenzij je een onbetaalde factuur hebt. Het formulier zegt `You won't be charged now unless you change plans.` en de kaart wordt simpelweg bij Stripe opgeslagen voor de volgende factuur. Alleen als je nog geen geldige facturatie hebt, zegt het formulier `Your card will be charged now.`, en zelfs dan wordt een Flex-account pas aan het einde van de maand afgerekend. Eventueel voorbetaald [tegoed](#credits) op je account wordt eerst op elke factuur toegepast voordat de kaart wordt belast.

### Beheerde sub-accounts

Als je account sub-accounts beheert (bijvoorbeeld één per site of omgeving, of white-label tenants), wordt alleen het hoofdaccount gefactureerd. Het gebruik van elk sub-account verschijnt als eigen regels op de Flex-factuur van het hoofdaccount, voorafgegaan door de naam van het sub-account, en sub-accounts delen de betaalmethode en factureringsstatus van het hoofdaccount.