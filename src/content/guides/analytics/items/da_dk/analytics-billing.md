Alle målinger, som du kan blive rate limited eller faktureret for, rapporteres på [Billing Analytics-siden](https://fastcomments.com/auth/my-account/analytics/billing).

Nogle eksempler på målinger, der spores:

- Sideindlæsninger (for den aktuelle måned)
- API-kreditter (for den aktuelle måned)
- Nye gemte kommentarer (for den aktuelle måned)
- Tenant-brugere
- SSO-brugere (almindelige SSO-brugere uden admin/moderator-rettigheder)
- SSO-admins (SSO-brugere med admin-flaggene `isAccountOwner` eller `isAdminAdmin` - faktureres separat fra almindelige SSO-brugere)
- SSO-moderatorer (SSO-brugere med flagget `isCommentModeratorAdmin` - faktureres separat fra almindelige SSO-brugere)
- Moderatorer
- Domæner

For de faste planer (`Creators` og `Pro`, samt `Mini`, `Plus` og `Business` for de konti, der har dem), fungerer disse målinger blot som en vejledning til at se, om du er tæt på eller har nået grænserne for din konto. `Unlimited`-planen har ingen grænser, så der viser de kun din forbrug.

For `Flex`-planen viser denne side en omkostningsopdeling af det aktuelle forbrug for den **næste** faktura. Det gør det nemt at forstå, hvordan du bliver faktureret, før det sker. Du kan se tidligere fakturaer under [Fakturahistorik](https://fastcomments.com/auth/my-account/billing-history). Hvordan hver linje tælles, og hvornår fakturan opkræves, er forklaret i [Fakturavejledningen](/guide-billing.html#how-flex-usage-is-measured).

Målingerne `Page Loads`, `API Credits` og `New Comments Stored` kan være op til ét minut forældede. De øvrige målinger er i realtid.

Disse oplysninger gemmes månedligt i ét år, eller indtil du sletter din tenant, af historiske årsager, men UI'en viser kun den aktuelle periode.