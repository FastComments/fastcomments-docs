De code stelt `urlId`, dat de commentaardraad identificeert, in op het pad van het artikel. Het artikel op `https://docs.example.com/docs/set-up-billing` heeft bijvoorbeeld de `urlId` `/docs/set-up-billing`. Queryparameters, de URL-hash en het domein maken geen deel uit van de waarde.

- Het wijzigen van de slug van een artikel verandert het pad, waarna het artikel een nieuwe, lege draad toont. Een redirect-regel in Document360 verplaatst de reacties niet. Alleen de titel wijzigen verandert de slug niet.
- Een artikel in de standaardtaal kan zowel met als zonder de taalcode in de URL beschikbaar zijn, zoals `/docs/en/set-up-billing` en `/docs/set-up-billing`. De code verwijdert de standaardtaalcode uit het pad, zodat beide URL's dezelfde draad tonen.
- Vertalingen in andere talen behouden hun taalcode in het pad, zodat elke vertaling zijn eigen draad heeft.

Het wijzigen van `DEFAULT_LANGUAGE` nadat er reacties zijn achtergelaten, verandert de `urlId` van sommige artikelen, die vervolgens een andere draad tonen.

Zie de [urlId-documentatie](/guide-customizations-and-configuration.html#url-id) voor meer informatie.