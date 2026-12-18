Die FastComments LTI 1.3-Integration folgt dem Prinzip der geringsten Privilegien: Sie verwendet nur die Start-Claims, die erforderlich sind, um den Benutzer zu identifizieren, Kommentare der richtigen Ressource und dem richtigen Kurs zuzuordnen und rollenbasierte Berechtigungen anzuwenden.

Der Rest dieser Seite ordnet jeden Claim zu, den die Integration verarbeitet, jeden LTI Advantage-Dienst, der nicht angefordert wird, und jede Kategorie von Daten, die nicht erfasst werden. Sicherheits- und Beschaffungsprüfer können die Antworten direkt aus den folgenden Tabellen entnehmen.

## Vom LMS erhaltene Datenelemente

Jeder LTI 1.3-Start enthält ein signiertes JWT vom LMS. FastComments extrahiert die folgenden Claims aus diesem JWT und verwendet nichts anderes:

| Feld | LTI-Claim | Zweck | Erforderlich | Gespeichert |
|-------|-----------|---------|----------|--------|
| Benutzerkennung | `sub` | Identifiziert den Benutzer konsistent über mehrere Starts hinweg, sodass dieselbe Person demselben FastComments SSO-Benutzer zugeordnet wird | Ja | Ja, als Teil einer stabilen internen SSO-ID |
| Anzeigename | `name` | Zuordnung, die neben den Kommentaren des Benutzers angezeigt wird | Ja (fällt auf „LMS User" zurück, wenn nicht vorhanden) | Ja |
| E-Mail | `email` | Kontenabgleich, Benachrichtigungen, Moderation, Support-Korrespondenz | Optional (die Integration funktioniert auch ohne) | Ja, wenn angegeben |
| Avatar-URL | `picture` | Wird bei den Kommentaren des Benutzers angezeigt | Optional | Nur die URL; FastComments lädt das Bild nicht herunter und hostet es nicht neu |
| Rollen | `https://purl.imsglobal.org/spec/lti/claim/roles` | Bestimmt, ob der Benutzer Administrator, Dozent (Moderator) oder Lernender ist | Ja | Abgeleitete `isAdmin` / `isModerator`-Flags auf der SSO-Sitzung |
| Kurskontext | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Ordnet den Kommentar-Thread dem richtigen LMS-Kurs zu | Ja | Ja, als Teil der aufgelösten Seitenkennung |
| Ressourcen-Link | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Ordnet Kommentare der richtigen Aktivität oder Tool-Platzierung innerhalb des Kurses zu | Ja, wenn vorhanden | Ja, als Teil der aufgelösten Seitenkennung |
| Deployment-ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Leitet den Start an die richtige FastComments Tenant-Konfiguration weiter | Ja | Ja, im FastComments LTI-Konfigurationseintrag |

## Bei der Registrierung deklarierte Claims und Scopes

Während der LTI 1.3 Dynamic Registration registriert sich FastComments mit `scope: ""` (keine zusätzlichen OAuth-Scopes) und deklariert nur diese OpenID Connect-Claims:

`iss`, `sub`, `name`, `email`, `picture`

Es registriert zwei Nachrichtentypen:

- `LtiResourceLinkRequest` - der Standard-Kursstart in FastComments.
- `LtiDeepLinkingRequest` - ermöglicht Dozenten, das FastComments-Tool innerhalb eines Kurses zu platzieren.

Es werden keine zusätzlichen Zugriffstoken vom LMS angefordert.

## Nicht angeforderte LTI Advantage-Dienste

| Dienst / Scope | Angefordert? | Grund |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Nein | Die Integration benötigt keinen Kurs-Kursplan; die Benutzeridentität kommt mit jedem Start |
| Assignment and Grade Services (AGS) - lineitem-, score-, result-Scopes | Nein | Die Integration ist notenbuchbewusst |
| Deep Linking über die Standard-Platzierungsrückgabe hinaus | Keine zusätzlichen Daten | Deep Linking wird nur für die Platzierung des Tools durch Dozenten verwendet; es werden keine Kursinhalte aufgelistet. Für die Collab Chat-Stile speichert FastComments den Titel und Text, den der Dozent in den eigenen Picker eingibt, nicht alles, was vom LMS gelesen wird |

## Nicht erfasste Daten

Über LTI hinaus fordert FastComments die folgenden Daten weder vom LMS noch vom Benutzer an oder erhält sie:

| Kategorie | Erfasst? |
|----------|------------|
| Noten der Studierenden | Nein |
| Abgaben von Aufgaben | Nein |
| Anwesenheitsaufzeichnungen | Nein |
| Vollständige Kurspläne | Nein |
| Behördliche Kennungen | Nein |
| Geburtsdatum | Nein |
| Postanschrift oder Telefonnummer | Nein |
| Finanzinformationen | Nein |
| LMS-Administrator-Anmeldeinformationen | Nein |

## Zugriffsgrenzen

- FastComments erhält Daten nur innerhalb eines autorisierten LTI 1.3-Starts, der mit den registrierten Schlüsseln des LMS signiert ist. Die Integration ruft nicht beim LMS zurück, um zusätzliche Informationen zu erhalten.
- Start-Tokens sind einmalig und kurzlebig. Wiederverwendete oder abgelaufene Tokens werden abgelehnt.
- LMS-Administratoren kontrollieren, wo das Tool innerhalb ihrer Plattform bereitgestellt wird. D2L Brightspace unterstützt beispielsweise org-unit-spezifische Scoping pro Deployment und Sicherheitseinstellungen pro Deployment, wodurch Administratoren das Tool auf bestimmte Kurse oder Org-Units beschränken können, anstatt es global verfügbar zu machen. Moodle, Blackboard, Sakai und Schoology bieten in ihren LTI 1.3-Implementierungen entsprechende Deployment-spezifische Kontrollen.

## Speicherung und Aufbewahrung

FastComments bewahrt LTI-abgeleitete Daten für die Dauer des aktiven Kommentardienstes und gemäß den vom Kunden konfigurierten Aufbewahrungseinstellungen auf. Kommentardaten werden in verschlüsselter Produktionsumgebung (encryption at rest) gespeichert. Bei Kontobeendigung oder schriftlicher Löschanforderung löscht oder anonymisiert FastComments die Kundendaten gemäß der geltenden Vereinbarung.

Ausführliche Details zur Speicherung und Datenverarbeitung finden Sie in der <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments-Datenschutzrichtlinie</a>.

## Überprüfungsrhythmus

Jede neue LTI-Funktion, die zusätzliche Claims, Scopes oder LTI Advantage-Dienste erfordern würde, wird vor der Veröffentlichung überprüft, um zu bestätigen, dass der angeforderte Zugriff erforderlich und im Verhältnis zur ausgelieferten Funktion angemessen ist.

## Kurze Erklärung für Sicherheitsfragebögen

> FastComments wendet das Prinzip der geringsten Privilegien und Datenminimierung auf seine LTI 1.3-Integration an. Die Integration verwendet nur die LTI-Start-Claims, die erforderlich sind, um den Benutzer zu authentifizieren (`sub`, `name`, `email`, `picture`), seine Rolle zu bestimmen und den Kurs und die Ressource zu identifizieren, zu denen die Kommentare gehören. FastComments fordert keine Names and Role Provisioning Services, Assignment and Grade Services, Notenbuchdaten, Anwesenheitsdaten, vollständige Kurspläne oder LMS-Administratorzugriff an. LMS-Administratoren behalten die Kontrolle darüber, in welchen Org-Units, Kursen und Deployments das Tool verfügbar ist.