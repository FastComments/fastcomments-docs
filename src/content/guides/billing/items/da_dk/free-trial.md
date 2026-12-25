Alle nye konti starter med en 30 dages gratis prøveperiode. Der kræves intet kort for at komme i gang, og der trækkes intet, før du gemmer en betalingsmetode.

### Prøveperiode-begrænsninger

Mens din konto ikke har gyldig betalingsinformation, gælder prøveperiode-begrænsningerne uanset hvilken plan du har valgt, for eksempel et par hundrede kommentarer om måneden. API-credits er undtagelsen: du får de månedlige API-credits fra den plan, du valgte, op til 50.000. Du kan se de nøjagtige tal, og hvor tæt du er på dem, på siden [Billing Analytics](https://fastcomments.com/auth/my-account/analytics/billing). Hvis du rammer en grænse, viser widgetten `This FastComments.com account has exceeded its limits.`

At gemme en betalingsmetode på siden [Billing Info](https://fastcomments.com/auth/my-account/billing-info) fjerner prøveperiode-begrænsningerne med det samme og anvender grænserne for den plan, du valgte. Hvis du har brug for at få prøveperiode-begrænsningerne fjernet, før du beslutter dig, kan du [kontakte support](https://fastcomments.com/auth/my-account/help).

### Domæner tilføjes automatisk

I prøveperioden tilføjes sider automatisk til din konto, første gang widgetten indlæses fra et nyt domæne, så du ikke behøver at konfigurere noget for at komme i gang. Du modtager en e-mail, hver gang det sker, med et link til at slå denne adfærd fra. På Flex stopper det, så snart betalingsinformationen er gemt, da yderligere sider faktureres. Se [Multiple Sites](/guide-multiple-sites.html#domain-limits).

### Påmindelser om prøveperioden

Omkring halvvejs i prøveperioden modtager brugere med tilladelsen `Billing Admin` en påmindelses-e-mail. Når prøveperioden er udløbet uden betalingsinformation, sendes påmindelses-e-mails hver tredje dag i op til tres dage. Hver påmindelse har et afmeldingslink, og de stopper, så snart du tilføjer betalingsinformation eller opsigter.

### Når prøveperioden slutter

Der trækkes intet automatisk ved prøveperiodens afslutning, da der ikke er noget kort på filen. I stedet:

- I de første tredive dage efter prøveperioden fortsætter widgetten med at virke, og dine API-credits forbliver de samme. Sideadministratorer ser en besked i widgetten om, at betalingsinformationen er forældet, og at kommentarer vil blive skjult efter tres dage. Besøgende ser den ikke.
- Derefter skjules kommentarerne, og besøgende ser `This FastComments account's billing information is more than sixty days out of date.` API-credits falder til 500 om måneden.

At tilføje en betalingsmetode på siden [Billing Info](https://fastcomments.com/auth/my-account/billing-info) løser begge dele med det samme. Dine data gemmes, så intet går tabt ved at vente.

Hvis du valgte Flex, trækkes der ikke, når du gemmer dit kort. Flex-fakturaer udstedes på den sidste dag i hver måned, og forbrug i den kalendermåned, du tilmeldte dig i, faktureres aldrig, så tidligst modtager din første faktura ved udgangen af måneden efter din tilmelding. Se [When You Are Charged](#when-you-are-charged).