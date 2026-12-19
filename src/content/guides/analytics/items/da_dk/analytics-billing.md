Eventuelle måltal, som du kan blive rate limited eller faktureret for, rapporteres på [Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing).

Nogle eksempler på måltal, der spores:

- Page Loads (for den aktuelle måned)
- API Credits (for den aktuelle måned)
- New Comments Stored (for den aktuelle måned)
- Tenant Users
- SSO Users (almindelige SSO-brugere uden admin/moderator-rettigheder)
- SSO Admins (SSO-brugere med admin-flaggene `isAccountOwner` eller `isAdminAdmin` - faktureres separat fra almindelige SSO-brugere)
- SSO Moderators (SSO-brugere med flagget `isCommentModeratorAdmin` - faktureres separat fra almindelige SSO-brugere)
- Moderators
- Domains

For de faste planer (`Creators` og `Pro`, samt `Mini`, `Plus` og `Business` for de konti, der har dem), fungerer disse måltal blot som en vejledning til at vide, om du er tæt på eller har nået grænserne for din konto.

For `Flex`-planen viser denne side en omkostningsopdeling af den aktuelle forbrug for den **næste** faktura. Dette gør det nemt at forstå, hvordan du
bliver faktureret, før det sker. Du kan se tidligere fakturaer i [Billing History](https://fastcomments.com/auth/my-account/billing-history). Hvordan hver linje tælles, og hvornår fakturan opkræves, er forklaret i [Billing guide](/guide-billing.html#how-flex-usage-is-measured).

Måltallene `Page Loads`, `API Credits` og `New Comments Stored` kan være op til ét minut forældede. De andre måltal er i realtid.

Disse oplysninger gemmes månedligt i ét år, eller indtil du sletter din tenant, af historiske årsager, men UI'et viser kun den aktuelle periode.