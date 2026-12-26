Standaard wordt FastComments geleverd met trainbare spamdetectie.

Terwijl je reacties modereert en ze markeert als **Spam**, of reacties die automatisch als **Spam** zijn gemarkeerd markeert als **Not Spam**, zal het spamdetectiesysteem van deze acties leren om nauwkeuriger te bepalen wat jij als spam wilt zien.

Reacties die als **Spam** zijn gemarkeerd, worden niet automatisch goedgekeurd, dus ze worden pas weergegeven als ze expliciet als **Not Spam** zijn gemarkeerd.

Spamdetectie kan worden uitgeschakeld via de pagina Comment Moderation Settings.

### Verschillende Spamdetectoren

FastComments ondersteunt drie manieren van spamdetectie:

1. Een traditionele Naïve-Bayes-classificator die continu wordt getraind en die wordt gedeeld door alle FastComments.com-tenants.
2. Een traditionele Naïve-Bayes-classificator die continu wordt getraind en die **geïsoleerd** is voor jouw tenant.
3. Gebruik van een LLM (large language model).

Iedereen heeft toegang tot de gedeelde en geïsoleerde Naïve-Bayes-classificatoren.

De LLM-optie kan worden geselecteerd op de pagina Comment Moderation Settings als je op Flex zit, dat wordt afgerekend op basis van gebruikte tokens, of op Unlimited, dat dit inbegrepen heeft.

### Trust Factor

FastComments past het spamfilter voor een gebruiker aan op basis van hoeveel vertrouwen deze krijgt voor de betreffende site.

Als beheerders bijvoorbeeld veel van hun reacties hebben vastgepind, dan zijn ze waarschijnlijk een zeer betrouwbare gebruiker. Of, als ze al lang lid zijn van de site en veel reacties hebben geplaatst, dan kan hun trust factor ook hoog zijn.

### SSO

Reacties geplaatst door SSO-gebruikers kunnen als spam worden beschouwd en worden als zodanig gecontroleerd. De uitzondering is als de SSO-gebruiker hetzelfde e-mailadres heeft als een tenant-gebruiker met een of meer van de volgende machtigingen:

- Account Owner
- Super Admin
- Comment Moderator Admin

Reacties van SSO-gebruikers met deze machtigingen worden niet op spam gecontroleerd.

### Herhaalde Berichten

FastComments detecteert en voorkomt herhaalde berichten. Het detecteert ook herhaalde berichten die erg op elkaar lijken om spam te helpen voorkomen. Dit kan niet worden uitgeschakeld, omdat het voorkomt dat ons platform voor misbruik wordt gebruikt. Als je een hoge trust factor hebt, wordt hiermee rekening gehouden bij het voorkomen van herhaalde berichten.