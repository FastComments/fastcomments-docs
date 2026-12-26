Soms moet FastComments e-mails sturen naar je gebruikers, vooral als je geen Secure SSO gebruikt.

Voorbeelden hiervan zijn het verifiëren van hun account of activiteit bij het plaatsen van een reactie voor de eerste keer. FastComments
stuurt ze ook meldingen voor antwoorden op hun reacties.

Wanneer FastComments e-mails stuurt naar je gebruikers, gebruiken we een standaard Afzendernaam en E-mailadres van `FastComments Robot` en `noreply@fastcomments.com`.

We gebruiken ook ons eigen logo in de voettekst van deze e-mails.

Als je FastComments Flex, Pro of Unlimited hebt, kan dit allemaal aangepast worden per domein via de "My Domains pagina":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formulier voor e-mailinstellingen per domein met de velden Afzendernaam, Afzender-e-mailadres en logo-upload'; title='Afzendernaam, e-mailadres en logo aanpassen' app-screenshot-end]

Bij het aanpassen van het logo dat in e-mails wordt getoond, zorg er dan voor dat de grootte die je uploadt dezelfde grootte is als die je wilt tonen in de voettekst van de e-mail.

### Bij het aanpassen van het `From Domain`

Als je het `From Domain` aanpast, moeten e-mailproviders en e-mailclients weten dat FastComments gemachtigd is om e-mails namens jou te versturen. Anders,
kan het definiëren van het `From Domain` zonder de onderstaande stappen te volgen er waarschijnlijk toe leiden dat e-mails in de spam terechtkomen.

#### 1. SPF instellen

Om FastComments in staat te stellen veilig e-mail te versturen als jouw domein, zorg ervoor dat je een SPF-record toevoegt dat ons dit toestaat.

Zorg ervoor dat er SPF-records zijn die `mail.fastcomments.com` en `sib.fastcomments.com` toestaan om e-mail te versturen als jouw domein.

Meer informatie over hoe je dit doet vind je hier: https://mailtrap.io/blog/multiple-spf-records/

#### 2. DKIM instellen

Naast SPF zou je DKIM moeten instellen. Zodra je DNS-configuratie gereed is, kun je op "Show Advanced" klikken op de domeinconfiguratiepagina
om de DKIM-instellingen per domein te tonen.

Je kunt ook [de API aanroepen](/guide-api.html#domain-config-structure) om de DKIM-configuratie in te stellen.

### Uitschrijflinks

Bij het gebruik van SSO kunnen de uitschrijffuncties die in e-mails en meldingen worden gebruikt aangepast worden [via de DomainConfigs API](/guide-api.html#domain-config-structure).

### E-mail Link Obfuscation

Als de domeinreputatie van je site ervoor zorgt dat meldingse-mails in de spam terechtkomen, kun je de "reactie bekijken"-knopen routeren via `fastcomments.com` in plaats van direct te linken naar je pagina. Mailboxproviders beoordelen elke link in de e-mailtekst op basis van de reputatie van de bestemming, dus wanneer jouw domein wordt gemarkeerd, dragen de kale links bij aan de spamscore, ongeacht hoe schoon je verzendconfiguratie is.

Schakel dit in onder "Show Advanced" op de My Domains pagina, in de sectie "Email Link Obfuscation". De instelling is per domein.

Wanneer ingeschakeld, worden links in vermeldings-, antwoord-, nieuwe-reactie-, subscribed-page-, profile-comment- en digest-e-mails herschreven naar korte tokens die bij klikken doorverwijzen naar de oorspronkelijke pagina. De bestemming is gekoppeld aan je tenant: de redirect stuurt alleen door naar URL's waarvan de host overeenkomt met een van je geconfigureerde domeinen, en tokens verlopen automatisch na 30 dagen.

De ervaring na het klikken is ongewijzigd. Lezers komen nog steeds op je pagina terecht met de reactie in beeld.