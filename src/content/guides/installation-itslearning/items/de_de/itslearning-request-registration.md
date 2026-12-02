Ein LTI-1.3-Tool, das sich noch nicht in der itslearning-App-Bibliothek befindet, muss von itslearning registriert werden. Die Entwicklerdokumentation von itslearning beschreibt zwei Wege:

- Registrierung in der App-Bibliothek. itslearning fügt ein Tool seiner globalen App-Bibliothek hinzu, wenn ein gemeinsamer Kunde dies anfragt. Die Anfrage läuft über Ihre lokale itslearning-Niederlassung.
- Nur-Site-Registrierung. Die Möglichkeit, Ihre eigene App nur für Ihre eigene Site zu registrieren, kann von Ihrem lokalen itslearning-Support aktiviert werden.

Kontaktieren Sie Ihren itslearning-Supportkontakt, fordern Sie einen dieser Wege für FastComments an und geben Sie die folgenden Werte an.

#### FastComments-Tool-Konfiguration

itslearning fragt beim Tool-Anbieter folgende Werte ab:

| itslearning-Feld | FastComments-Wert |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Datenschutzstufe

Die Datenschutzstufe von itslearning für ein Tool ist standardmäßig Anonymous. Fordern Sie eine Datenschutzstufe an, die Name und E-Mail-Adresse des Benutzers übermittelt. FastComments verwendet den Namen als Anzeigename des Kommentators und die E-Mail-Adresse für Benachrichtigungen. Wenn kein Name übermittelt wird, werden Kommentatoren als "LMS User" angezeigt.

#### Deployment ID

itslearning kann für jede Kunden-Site eine eigene Deployment ID generieren oder eine globale Deployment ID für das Tool verwenden. Fordern Sie eine Deployment ID für Ihre Site an.

#### Von itslearning zurückgegebene Werte

Nach der Registrierung stellt itslearning Folgendes bereit:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Bewahren Sie diese für den nächsten Schritt auf.