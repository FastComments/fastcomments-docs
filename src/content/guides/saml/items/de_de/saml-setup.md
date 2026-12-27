Die Einrichtung der SAML-Authentifizierung in FastComments erfordert sowohl eine Konfiguration in Ihrem Admin-Dashboard als auch eine Einrichtung bei Ihrem Identitätsanbieter.

### Voraussetzungen

Bevor Sie SAML konfigurieren, stellen Sie sicher, dass Sie Folgendes haben:

- Den FastComments Unlimited-Plan oder einen individuellen Enterprise-Plan. Creators, Flex und Pro enthalten kein SAML, mit Ausnahme einiger älterer Flex- und Pro-Konten, die es bereits haben.
- Administrativen Zugriff auf Ihr FastComments-Konto
- Administrativen Zugriff auf Ihren Identitätsanbieter
- Die SAML-Metadaten oder Zertifikatsinformationen Ihres IdP

### Zugriff auf die SAML-Konfiguration

1. Melden Sie sich in Ihrem [FastComments Admin-Dashboard](https://fastcomments.com/auth/my-account) an
2. Navigieren Sie zu **API/SSO Settings** in der linken Seitenleiste
3. Klicken Sie auf die Schaltfläche **SAML Config**

Wenn Sie die Schaltfläche SAML Config nicht sehen, überprüfen Sie Folgendes:
- Das Paket Ihres Kontos enthält SAML (Unlimited oder ein individueller Enterprise-Plan)
- Sie haben administrative Berechtigungen
- Ihr Benutzer hat die Rollen API Admin oder Admin Admin

### Grundlegende SAML-Konfiguration

#### SAML-Authentifizierung aktivieren

1. Aktivieren Sie das Kontrollkästchen **Enable SAML Authentication**
2. Dies aktiviert SAML für Ihren Tenant und macht die Konfigurationsfelder verfügbar

#### Pflichtfelder

**IdP Single Sign-On URL** *(Erforderlich)*
- Die URL, zu der Benutzer zur Authentifizierung weitergeleitet werden
- Wird normalerweise von Ihrem Identitätsanbieter bereitgestellt
- Beispiel: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509-Zertifikat** *(Erforderlich)*
- Das öffentliche Zertifikat Ihres Identitätsanbieters
- Wird verwendet, um die Authentizität von SAML-Antworten zu überprüfen
- Muss das vollständige Zertifikat mit BEGIN/END-Markern enthalten
- Beispielformat:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Optionale Felder

**IdP Entity ID / Issuer**
- Identifiziert Ihren Identitätsanbieter
- Wenn leer gelassen, wird standardmäßig Ihre FastComments-URL verwendet
- Sollte mit dem in Ihrem IdP konfigurierten Issuer übereinstimmen

### Erweiterte Konfiguration

#### Sicherheitseinstellungen

**Signaturalgorithmus**
- Standardmäßig SHA-256 (empfohlen)
- Optionen: SHA-1, SHA-256, SHA-512
- Sollte mit der Konfiguration Ihres IdP übereinstimmen

**Digest-Algorithmus**
- Standardmäßig SHA-256 (empfohlen)
- Wird für die Digest-Berechnung in SAML-Antworten verwendet
- Sollte mit der Konfiguration Ihres IdP übereinstimmen

**Name ID Format**
- Standardmäßig das E-Mail-Adressformat
- Bestimmt, wie Benutzerkennungen formatiert werden
- Gängige Optionen: Email Address, Persistent, Transient

#### Verschlüsselung (Optional)

**Privater Schlüssel zur Entschlüsselung**
- Nur erforderlich, wenn Ihr IdP SAML-Assertions verschlüsselt
- Fügen Sie Ihren privaten Schlüssel zur Entschlüsselung ein
- Die meisten Bereitstellungen erfordern keine Assertion-Verschlüsselung

### Speichern der Konfiguration

1. Überprüfen Sie alle Einstellungen auf Richtigkeit
2. Klicken Sie auf **Save SAML Configuration**
3. Das System validiert Ihre Konfiguration
4. Bei Erfolg sehen Sie eine Bestätigungsmeldung

### Nächste Schritte

Nach dem Speichern Ihrer FastComments SAML-Konfiguration:

1. Konfigurieren Sie Ihren Identitätsanbieter mit den Service-Provider-Informationen
2. Testen Sie den Authentifizierungsablauf
3. Richten Sie Benutzerrollen und Berechtigungen nach Bedarf ein

Die Service-Provider-Informationen, die Sie für die Konfiguration Ihres IdP benötigen, werden angezeigt, sobald SAML aktiviert ist.