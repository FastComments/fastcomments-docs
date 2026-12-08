Med SSO, eller single sign-on, kommenterer brugere, der er logget ind på din Joomla-side, under deres Joomla-konto. Der er ingen separate konti at oprette og ingen brugersynkronisering at køre. Indstillingerne findes under pluginnets **Single Sign-On**-fane.

<div class="screenshot white-bg">
    <div class="title">Single Sign-On Indstillinger</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On Indstillinger" />
</div>

## SSO-tilstande

### None

Standardindstillingen. Besøgende kommenterer som gæster eller med en FastComments-konto.

### Secure

Signerer hver brugers identitet med din API Secret ved hjælp af [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), så FastComments kan verificere den. Dette er den eneste tilstand, der forhindrer en besøgende i at skrive som en anden bruger, og det er den anbefalede tilstand, når API Secret er indstillet. Indtil en API Secret er indtastet, fungerer Secure som None, så widgetten beder altså aldrig loggede brugere om at logge ind igen.

### Simple

Sender brugerens navn, e-mail og avatar til FastComments uden en signatur. Der kræves ingen API Secret.

## Andre indstillinger

| Indstilling | Beskrivelse |
|---|---|
| **Commenter Name** | Vis Joomla **Name** eller **Username** på kommentarer. |
| **Gravatar Avatars** | Brug hver brugers Gravatar som deres avatar. Gravatar-URL'en indeholder en hash af brugerens e-mailadresse. |

Joomla Super Users sendes til FastComments som administratorer, så de kan moderere fra kommentar-widgetten. Widgettens login- og logout-links går til Joomlas login-side og logout-opgave og returnerer brugeren til artiklen.

<sup>(Valgfrit)</sup> Tilføj dine administratorer til [Users & Administrators](https://fastcomments.com/auth/my-account/users) og moderatorer til [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) for at aktivere statistiksporing for dem.

## Ændring af brugerdataene

Før brugerdataene signeres, udsender pluginnet hændelsen `onFastCommentsUserData`. Et plugin kan ændre dataene, f.eks. for at tilføje en `displayLabel` eller sætte `isModerator` for en brugergruppe. Hændelsens argumenter er `subject` (Joomla-brugeren), `userData` og `mode` (`secure` eller `simple`). [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) indeholder et eksempelplugin.

For hvordan SSO fungerer generelt, se [SSO-sektionen](/guide-customizations-and-configuration.html#sso) i tilpasningsdokumentationen.