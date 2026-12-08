Met SSO, of single sign-on, reageren gebruikers die zijn ingelogd op uw Joomla-site onder hun Joomla-account. Er hoeven geen aparte accounts te worden aangemaakt en er hoeft geen gebruikerssynchronisatie te worden uitgevoerd. De instellingen bevinden zich op het tabblad **Single Sign-On** van de plugin.

<div class="screenshot white-bg">
    <div class="title">Single Sign-On instellingen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On instellingen" />
</div>

## SSO-modi

### None

De standaardinstelling. Bezoekers reageren als gast of met een FastComments-account.

### Secure

Ondertekent de identiteit van elke gebruiker met uw API Secret via [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), zodat FastComments deze kan verifiëren. Dit is de enige modus die voorkomt dat een bezoeker reageert als een andere gebruiker, en dit is de aanbevolen modus zodra de API Secret is ingesteld. Zolang er geen API Secret is ingevuld, werkt Secure als None, zodat de widget ingelogde gebruikers nooit vraagt om opnieuw in te loggen.

### Simple

Geeft de naam, het e-mailadres en de avatar van de gebruiker door aan FastComments zonder handtekening. Er is geen API Secret nodig.

## Overige instellingen

| Instelling | Beschrijving |
|---|---|
| **Commenter Name** | Toon de Joomla **Naam** of de **Gebruikersnaam** bij reacties. |
| **Gravatar Avatars** | Gebruik de Gravatar van elke gebruiker als avatar. De Gravatar-URL bevat een hash van het e-mailadres van de gebruiker. |

Joomla Super Users worden als beheerders aan FastComments doorgegeven, zodat ze kunnen modereren vanuit de reactiewidget. De inlog- en uitloglinks van de widget verwijzen naar de inlogpagina en de uitlogtaak van Joomla en brengen de gebruiker terug naar het artikel.

<sup>(Optioneel)</sup> Voeg uw beheerders toe aan [Users & Administrators](https://fastcomments.com/auth/my-account/users) en moderators aan [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) om statistieken voor hen bij te houden.

## De gebruikersgegevens wijzigen

Voordat de gebruikersgegevens worden ondertekend, activeert de plugin de `onFastCommentsUserData`-gebeurtenis. Een plugin kan de gegevens wijzigen, bijvoorbeeld om een `displayLabel` toe te voegen of `isModerator` in te stellen voor een gebruikersgroep. De argumenten van de gebeurtenis zijn `subject` (de Joomla-gebruiker), `userData` en `mode` (`secure` of `simple`). De [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) bevat een voorbeeldplugin.

Zie de [SSO-sectie](/guide-customizations-and-configuration.html#sso) van de aanpassingsdocumentatie voor meer informatie over hoe SSO in het algemeen werkt.