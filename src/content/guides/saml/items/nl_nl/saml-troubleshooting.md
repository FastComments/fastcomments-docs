Deze gids behandelt veelvoorkomende SAML-authenticatieproblemen en hun oplossingen.

### Certificaat- en Beveiligingsproblemen

#### Ongeldig Certificaat Fout

**Symptomen**:
- "Certificate validation failed" fout
- Gebruikers kunnen SAML-authenticatie niet voltooien
- SAML-responses worden geweigerd

**Veelvoorkomende Oorzaken**:
- Certificaatformaat is onjuist
- Certificaat is verlopen
- Verkeerd certificaat is verstrekt
- Extra tekens of witruimte in certificaat

**Oplossingen**:
1. **Controleer Certificaatformaat**:
   - Zorg ervoor dat het certificaat de `-----BEGIN CERTIFICATE-----` en `-----END CERTIFICATE-----` markeringen bevat
   - Verwijder eventuele extra witruimte of regeleinden
   - Kopieer het certificaat rechtstreeks vanuit IdP-metadata of configuratie

2. **Controleer Certificaatgeldigheid**:
   - Controleer of het certificaat niet verlopen is
   - Bevestig dat het certificaat voor de juiste IdP is
   - Gebruik online certificaatvalidatoren om het formaat te controleren

3. **Download Certificaat Opnieuw**:
   - Download een vers certificaat van de IdP
   - Gebruik de IdP-metadata URL indien beschikbaar
   - Bevestig dat het certificaat overeenkomt met de huidige IdP-configuratie

#### Handtekeningverificatie Mislukt

**Symptomen**:
- Fouten bij validatie van SAML-assertion handtekening
- Authenticatie mislukt na IdP-login
- "Invalid signature" foutmeldingen

**Oplossingen**:
1. **Algoritme-mismatch**:
   - Controleer of het handtekeningalgoritme in FastComments overeenkomt met de IdP
   - Probeer verschillende handtekeningalgoritmen (SHA-256, SHA-1, SHA-512)
   - Controleer of het digest-algoritme overeenkomt met de IdP-configuratie

2. **Certificaatproblemen**:
   - Zorg ervoor dat het juiste ondertekeningscertificaat is geconfigureerd
   - Controleer of het certificaat overeenkomt met de privésleutel die door de IdP wordt gebruikt
   - Controleer op certificaatrotatie in de IdP

### Configuratieproblemen

#### Verkeerde Entity ID of ACS URL

**Symptomen**:
- IdP meldt "Unknown Service Provider"
- SAML-responses gaan naar verkeerd endpoint
- Authenticatie wordt niet voltooid

**Oplossingen**:
1. **Controleer SP-informatie**:
   - Kopieer de exacte Entity ID uit de FastComments-configuratie
   - Zorg ervoor dat de ACS URL overeenkomt met het formaat: `https://fastcomments.com/saml/callback/{tenant-id}`
   - Controleer op typefouten in de tenant ID

2. **IdP-configuratie**:
   - Werk de IdP bij met de juiste SP Entity ID
   - Configureer de juiste ACS/Reply URL
   - Controleer de IdP-binding-instellingen (HTTP-POST heeft de voorkeur)

#### Ontbrekende of Onjuiste Attributen

**Symptomen**:
- Gebruikers aangemaakt zonder juiste rollen
- Ontbrekende gebruikersprofielinformatie
- "Email required" fouten

**Oplossingen**:
1. **E-mailattribuut**:
   - Zorg ervoor dat de IdP het e-mailattribuut verstuurt
   - Controleer de attribuutnaamtoewijzing (email, emailAddress, etc.)
   - Controleer of de e-mailwaarde een geldig e-mailadres is

2. **Rolattributen**:
   - Bevestig dat de IdP rol/groep-informatie verstuurt
   - Controleer of de rolattribuutnamen overeenkomen met wat FastComments verwacht
   - Controleer of de rolwaarden exact overeenkomen met de FastComments rolnamen

3. **Attribuutformaat**:
   - Test zowel array- als komma-gescheiden rolformaten
   - Zorg ervoor dat attribuutwaarden geen extra witruimte bevatten
   - Controleer op hoofdlettergevoeligheid in rolnamen

### Authenticatiestroom Problemen

#### Redirect Loop

**Symptomen**:
- Browser redirect eindeloos tussen FastComments en IdP
- Authenticatie wordt nooit voltooid
- Meerdere redirects zichtbaar in de developer tools van de browser

**Oplossingen**:
1. **Controleer SP-configuratie**:
   - Controleer of de Entity ID exact overeenkomt met de IdP-configuratie
   - Zorg ervoor dat de ACS URL correct is geconfigureerd in de IdP
   - Controleer op afsluitende slashes in URL's

2. **Sessieproblemen**:
   - Verwijder browsercookies en probeer opnieuw
   - Test in een incognito/privé browservenster
   - Controleer op instellingen voor sessietimeout

#### Toegang Geweigerd Na Authenticatie

**Symptomen**:
- SAML-authenticatie slaagt
- Gebruiker wordt doorgestuurd naar FastComments
- "Access denied" of permissiefout wordt weergegeven

**Oplossingen**:
1. **Roltoewijzing**:
   - Controleer of de gebruiker de juiste rollen heeft in de IdP
   - Controleer of het rolattribuut wordt verstuurd in de SAML-response
   - Bevestig dat de rolnamen exact overeenkomen met de vereisten van FastComments

2. **Pakketbeperkingen**:
   - Controleer of het account het Unlimited plan of een custom enterprise plan heeft
   - Controleer of de SAML-functie is ingeschakeld voor het pakket
   - Neem contact op met support als het pakket SAML bevat maar de functie niet beschikbaar is

### Identiteitsprovider Specifieke Problemen

#### Microsoft Azure AD

**Veelvoorkomende Problemen**:
- App-roltoewijzingen worden niet weerspiegeld in tokens
- Claims worden niet correct verstuurd
- Vereisten voor gebruikerstoewijzing

**Oplossingen**:
- Controleer de gebruikerstoewijzing aan de FastComments-applicatie
- Controleer of app-rollen correct zijn geconfigureerd
- Zorg ervoor dat de claimstoewijzing de vereiste attributen bevat

#### Okta

**Veelvoorkomende Problemen**:
- Groepsfilters werken niet correct
- Attribuutstatements verkeerd geconfigureerd
- Problemen met applicatietoewijzing

**Oplossingen**:
- Controleer de attribuutstatement-configuratie
- Controleer groepstoewijzing en filterregels
- Controleer of de applicatie is toegewezen aan de juiste gebruikers/groepen

#### Google Workspace

**Veelvoorkomende Problemen**:
- Custom attributen worden niet correct toegewezen
- Groepslidmaatschap wordt niet verstuurd
- Configuratiefouten in de SAML-applicatie

**Oplossingen**:
- Configureer een custom schema voor rolattributen
- Controleer de propagatie van groepslidmaatschap
- Controleer de attribuuttoewijzing van de SAML-applicatie

### Netwerk- en Verbindingsproblemen

#### Timeout Fouten

**Symptomen**:
- Authenticatieproces verloopt op time-out
- "Request timeout" of vergelijkbare fouten
- Trage authenticatiestroom

**Oplossingen**:
1. **Netwerkconnectiviteit**:
   - Controleer of firewallregels communicatie met FastComments toestaan
   - Controleer de DNS-resolutie voor fastcomments.com
   - Test de netwerkconnectiviteit van IdP naar FastComments

2. **Prestatieproblemen**:
   - Controleer de responstijden van de IdP
   - Controleer of de validatie van de certificaatketen niet traag is
   - Houd rekening met netwerklatentie tussen IdP en gebruikers

#### SSL/TLS Problemen

**Symptomen**:
- Certificaatwaarschuwingen tijdens authenticatie
- SSL-handshake-fouten
- "Secure connection failed" fouten

**Oplossingen**:
- Zorg ervoor dat alle SAML-endpoints HTTPS gebruiken
- Controleer de certificaatgeldigheid voor alle betrokken domeinen
- Controleer de TLS-versiecompatibiliteit

### Debuggen en Logging

#### Inschakelen van Debug-informatie

1. **Browser Developer Tools**:
   - Monitor het Network-tabblad tijdens de SAML-stroom
   - Controleer de Console op JavaScript-fouten
   - Onderzoek SAML POST-requests (indien zichtbaar)

2. **IdP-logging**:
   - Schakel SAML-debugging in uw IdP in
   - Bekijk IdP-logs voor details over SAML-requests/responses
   - Controleer op problemen met attribuuttoewijzing

#### Veelvoorkomende Logmeldingen

**FastComments Logs**:
- "SAML config not found" - SAML niet ingeschakeld of verkeerd geconfigureerd
- "Invalid certificate" - Certificaatvalidatie mislukt
- "Missing email attribute" - Vereiste e-mail niet verstrekt in de SAML-response

**IdP Logs**:
- "Unknown service provider" - Entity ID mismatch
- "Invalid ACS URL" - Assertion Consumer Service URL onjuist
- "User not assigned" - Gebruiker heeft geen toegang tot de SAML-applicatie

### Hulp Krijgen

#### Te Verzamelen Informatie

Wanneer u contact opneemt met support, verstrek dan:
- Exacte foutmeldingen en tijdstempels
- SAML-configuratiedetails (zonder gevoelige gegevens)
- IdP-type en -versie
- Stappen om het probleem te reproduceren
- Browser- en netwerkinformatie

#### FastComments Support

Voor SAML-gerelateerde problemen:
1. Gebruik het [supportportaal](https://fastcomments.com/auth/my-account/help)
2. Vermeld de tenant ID en de e-mailadressen van betrokken gebruikers
3. Verstrek foutmeldingen en configuratiedetails
4. Geef het IdP-type en de configuratiebenadering op

#### IdP Support

Voor IdP-specifieke problemen:
- Raadpleeg de IdP-documentatie voor SAML-probleemoplossing
- Gebruik de IdP-supportkanalen voor configuratieproblemen
- Maak gebruik van IdP-communityforums voor veelvoorkomende problemen

### Preventietips

#### Beste Praktijken

1. **Test Grondig**:
   - Test configuratiewijzigingen in een niet-productieomgeving
   - Verifieer met meerdere testgebruikers
   - Documenteer werkende configuraties

2. **Monitor Regelmatig**:
   - Stel monitoring in voor SAML-authenticatiefouten
   - Bekijk de vervaldatums van certificaten
   - Monitor op wijzigingen in de IdP-configuratie

3. **Documentatie**:
   - Onderhoud documentatie van de SAML-configuratie
   - Documenteer eventuele custom configuraties of workarounds
   - Houd contactinformatie bij van IdP-beheerders

#### Proactief Onderhoud

1. **Certificaatbeheer**:
   - Monitor de vervaldatums van certificaten
   - Plan procedures voor certificaatrotatie
   - Test certificaatupdates vóór het verstrijken

2. **Configuratiebeoordelingen**:
   - Beoordeel de SAML-configuratie regelmatig
   - Controleer of de IdP-configuratie actueel blijft
   - Werk de documentatie bij wanneer wijzigingen worden doorgevoerd