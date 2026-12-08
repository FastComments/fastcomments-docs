Mit SSO (Single Sign-On) kommentieren Benutzer, die auf Ihrer Joomla-Website angemeldet sind, unter ihrem Joomla-Konto. Es müssen keine separaten Konten erstellt und keine Benutzersynchronisierung ausgeführt werden. Die Einstellungen finden Sie im Tab **Single Sign-On** des Plugins.

<div class="screenshot white-bg">
    <div class="title">Single Sign-On Einstellungen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On Einstellungen" />
</div>

## SSO-Modi

### None

Der Standard. Besucher kommentieren als Gäste oder mit einem FastComments-Konto.

### Secure

Signiert die Identität jedes Benutzers mit Ihrem API Secret mittels [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), sodass FastComments sie verifizieren kann. Dies ist der einzige Modus, der verhindert, dass ein Besucher als anderer Benutzer postet, und er ist der empfohlene Modus, sobald das API Secret gesetzt ist. Solange kein API Secret eingegeben wurde, funktioniert Secure wie None, sodass das Widget angemeldete Benutzer nie auffordert, sich erneut anzumelden.

### Simple

Übergibt Name, E-Mail und Avatar des Benutzers ohne Signatur an FastComments. Es wird kein API Secret benötigt.

## Weitere Einstellungen

| Einstellung | Beschreibung |
|---|---|
| **Commenter Name** | Zeigt bei Kommentaren den Joomla-**Name** oder den **Username** an. |
| **Gravatar Avatars** | Verwendet den Gravatar jedes Benutzers als Avatar. Die Gravatar-URL enthält einen Hash der E-Mail-Adresse des Benutzers. |

Joomla Super Users werden als Administratoren an FastComments übergeben, sodass sie über das Kommentar-Widget moderieren können. Die Anmelde- und Abmelde-Links des Widgets führen zur Joomla-Anmeldeseite bzw. zur Abmelde-Aufgabe und bringen den Benutzer zurück zum Artikel.

<sup>(Optional)</sup> Fügen Sie Ihre Administratoren zu [Users & Administrators](https://fastcomments.com/auth/my-account/users) und Moderatoren zu [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) hinzu, um die Statistikverfolgung für sie zu aktivieren.

## Ändern der Benutzerdaten

Bevor die Benutzerdaten signiert werden, löst das Plugin das Ereignis `onFastCommentsUserData` aus. Ein Plugin kann die Daten ändern, um beispielsweise ein `displayLabel` hinzuzufügen oder `isModerator` für eine Benutzergruppe zu setzen. Die Argumente des Ereignisses sind `subject` (der Joomla-Benutzer), `userData` und `mode` (`secure` oder `simple`). Das [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) enthält ein Beispiel-Plugin.

Wie SSO im Allgemeinen funktioniert, erfahren Sie im [SSO-Abschnitt](/guide-customizations-and-configuration.html#sso) der Anpassungs-Dokumentation.