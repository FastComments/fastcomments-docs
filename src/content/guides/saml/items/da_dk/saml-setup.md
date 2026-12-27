Opsætning af SAML-godkendelse i FastComments kræver både konfiguration i dit admin-dashboard og opsætning hos din identitetsudbyder.

### Forudsætninger

Inden du konfigurerer SAML, skal du sikre dig, at du har:

- FastComments Unlimited-planen eller en tilpasset enterprise-plan. Creators, Flex og Pro inkluderer ikke SAML, bortset fra nogle ældre Flex- og Pro-konti, der allerede har det.
- Administrativ adgang til din FastComments-konto
- Administrativ adgang til din identitetsudbyder
- Din IdP's SAML-metadata eller certifikatoplysninger

### Adgang til SAML-konfiguration

1. Log ind på dit [FastComments admin-dashboard](https://fastcomments.com/auth/my-account)
2. Naviger til **API/SSO Settings** i venstre sidebjælke
3. Klik på knappen **SAML Config**

Hvis du ikke kan se SAML Config-knappen, skal du kontrollere, at:
- Din kontos pakke inkluderer SAML (Unlimited eller en tilpasset enterprise-plan)
- Du har administrative rettigheder
- Din bruger har rollerne API Admin eller Admin Admin

### Grundlæggende SAML-konfiguration

#### Aktivér SAML-godkendelse

1. Markér afkrydsningsfeltet **Enable SAML Authentication**
2. Dette aktiverer SAML for din tenant og gør konfigurationsfelterne tilgængelige

#### Påkrævede felter

**IdP Single Sign-On URL** *(Påkrævet)*
- URL'en, hvor brugere bliver omdirigeret til for godkendelse
- Leveres normalt af din identitetsudbyder
- Eksempel: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Påkrævet)*
- Det offentlige certifikat fra din identitetsudbyder
- Bruges til at verificere ægtheden af SAML-svar
- Skal indeholde hele certifikatet med BEGIN/END-markører
- Eksempel på format:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Valgfrie felter

**IdP Entity ID / Issuer**
- Identificerer din identitetsudbyder
- Hvis det efterlades tomt, bruges som standard din FastComments-URL
- Skal svare til issuer konfigureret i din IdP

### Avanceret konfiguration

#### Sikkerhedsindstillinger

**Signature Algorithm**
- Standard er SHA-256 (anbefalet)
- Muligheder: SHA-1, SHA-256, SHA-512
- Skal svare til din IdP's konfiguration

**Digest Algorithm**
- Standard er SHA-256 (anbefalet)
- Bruges til digest-beregning i SAML-svar
- Skal svare til din IdP's konfiguration

**Name ID Format**
- Standard er Email Address-format
- Bestemmer, hvordan brugeridentifikatorer formateres
- Almindelige muligheder: Email Address, Persistent, Transient

#### Kryptering (valgfrit)

**Private Key for Decryption**
- Kræves kun, hvis din IdP krypterer SAML-assertions
- Indsæt din private nøgle, der bruges til dekryptering
- De fleste installationer kræver ikke assertion-kryptering

### Gem konfiguration

1. Gennemgå alle indstillinger for nøjagtighed
2. Klik på **Save SAML Configuration**
3. Systemet vil validere din konfiguration
4. Hvis det lykkes, vil du se en bekræftelsesbesked

### Næste trin

Efter at have gemt din FastComments SAML-konfiguration:

1. Konfigurer din identitetsudbyder med Service Provider-oplysningerne
2. Test godkendelsesflowet
3. Opsæt brugerroller og tilladelser efter behov

Service Provider-oplysningerne, der kræves til din IdP-konfiguration, vises, når SAML er aktiveret.