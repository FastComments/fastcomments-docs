Het instellen van SAML-authenticatie in FastComments vereist zowel configuratie in je admin-dashboard als instellingen in je identity provider.

### Vereisten

Voordat je SAML configureert, zorg dat je het volgende hebt:

- Het FastComments Unlimited-abonnement of een aangepast enterprise-abonnement. Creators, Flex en Pro bevatten geen SAML, behalve enkele oudere Flex- en Pro-accounts die het al hebben.
- Administratieve toegang tot je FastComments-account
- Administratieve toegang tot je identity provider
- De SAML-metadata of certificaatinformatie van je IdP

### Toegang tot de SAML-configuratie

1. Log in op je [FastComments admin-dashboard](https://fastcomments.com/auth/my-account)
2. Ga naar **API/SSO Settings** in de linkerzijbalk
3. Klik op de knop **SAML Config**

Als je de knop SAML Config niet ziet, controleer dan of:
- Het pakket van je account SAML bevat (Unlimited of een aangepast enterprise-abonnement)
- Je administratieve rechten hebt
- Je gebruiker de rollen API Admin of Admin Admin heeft

### Basisconfiguratie van SAML

#### SAML-authenticatie inschakelen

1. Vink het selectievakje **Enable SAML Authentication** aan
2. Dit activeert SAML voor je tenant en maakt de configuratievelden beschikbaar

#### Verplichte velden

**IdP Single Sign-On URL** *(Verplicht)*
- De URL waar gebruikers naartoe worden doorgestuurd voor authenticatie
- Wordt meestal geleverd door je identity provider
- Voorbeeld: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Verplicht)*
- Het openbare certificaat van je identity provider
- Wordt gebruikt om de authenticiteit van SAML-responses te verifiëren
- Moet het volledige certificaat bevatten met BEGIN/END-markers
- Voorbeeldformaat:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Optionele velden

**IdP Entity ID / Issuer**
- Identificeert je identity provider
- Indien leeg gelaten, wordt standaard je FastComments-URL gebruikt
- Moet overeenkomen met de issuer die in je IdP is geconfigureerd

### Geavanceerde configuratie

#### Beveiligingsinstellingen

**Signature Algorithm**
- Standaard SHA-256 (aanbevolen)
- Opties: SHA-1, SHA-256, SHA-512
- Moet overeenkomen met de configuratie van je IdP

**Digest Algorithm**
- Standaard SHA-256 (aanbevolen)
- Wordt gebruikt voor de digest-berekening in SAML-responses
- Moet overeenkomen met de configuratie van je IdP

**Name ID Format**
- Standaard het formaat E-mailadres
- Bepaalt hoe gebruikersidentificatoren worden opgemaakt
- Veelvoorkomende opties: Email Address, Persistent, Transient

#### Encryptie (optioneel)

**Private Key for Decryption**
- Alleen nodig als je IdP SAML-asserties versleutelt
- Plak hier je privésleutel die wordt gebruikt voor ontsleuteling
- De meeste implementaties vereisen geen assertie-encryptie

### Configuratie opslaan

1. Controleer alle instellingen op juistheid
2. Klik op **Save SAML Configuration**
3. Het systeem valideert je configuratie
4. Bij succes zie je een bevestigingsbericht

### Volgende stappen

Na het opslaan van je FastComments SAML-configuratie:

1. Configureer je identity provider met behulp van de Service Provider-informatie
2. Test de authenticatiestroom
3. Stel waar nodig gebruikersrollen en machtigingen in

De Service Provider-informatie die je nodig hebt voor je IdP-configuratie wordt weergegeven zodra SAML is ingeschakeld.