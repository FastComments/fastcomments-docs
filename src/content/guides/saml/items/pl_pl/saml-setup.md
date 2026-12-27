Konfiguracja uwierzytelniania SAML w FastComments wymaga zarówno konfiguracji w panelu administracyjnym, jak i konfiguracji u dostawcy tożsamości.

### Wymagania wstępne

Przed skonfigurowaniem SAML upewnij się, że masz:

- Plan FastComments Unlimited lub niestandardowy plan enterprise. Plany Creators, Flex i Pro nie zawierają SAML, z wyjątkiem niektórych starszych kont Flex i Pro, które już go posiadają.
- Dostęp administracyjny do swojego konta FastComments
- Dostęp administracyjny do swojego dostawcy tożsamości
- Metadane SAML lub informacje o certyfikacie swojego IdP

### Dostęp do konfiguracji SAML

1. Zaloguj się do [panelu administracyjnego FastComments](https://fastcomments.com/auth/my-account)
2. Przejdź do **API/SSO Settings** na lewym pasku bocznym
3. Kliknij przycisk **SAML Config**

Jeśli nie widzisz przycisku SAML Config, sprawdź, czy:
- Pakiet Twojego konta zawiera SAML (Unlimited lub niestandardowy plan enterprise)
- Masz uprawnienia administracyjne
- Twój użytkownik ma role API Admin lub Admin Admin

### Podstawowa konfiguracja SAML

#### Włączanie uwierzytelniania SAML

1. Zaznacz pole wyboru **Enable SAML Authentication**
2. To aktywuje SAML dla Twojej tenanta i udostępni pola konfiguracyjne

#### Pola wymagane

**IdP Single Sign-On URL** *(Wymagane)*
- Adres URL, na którym użytkownicy będą przekierowywani w celu uwierzytelnienia
- Zwykle dostarczany przez dostawcę tożsamości
- Przykład: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Wymagane)*
- Certyfikat publiczny od Twojego dostawcy tożsamości
- Używany do weryfikacji autentyczności odpowiedzi SAML
- Musi zawierać pełny certyfikat ze znacznikami BEGIN/END
- Przykładowy format:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Pola opcjonalne

**IdP Entity ID / Issuer**
- Identyfikuje Twojego dostawcę tożsamości
- Jeśli pozostawione puste, domyślnie używany jest Twój adres URL FastComments
- Powinien być zgodny z wystawcą (issuer) skonfigurowanym w Twoim IdP

### Konfiguracja zaawansowana

#### Ustawienia zabezpieczeń

**Signature Algorithm**
- Domyślnie SHA-256 (zalecane)
- Opcje: SHA-1, SHA-256, SHA-512
- Powinien być zgodny z konfiguracją Twojego IdP

**Digest Algorithm**
- Domyślnie SHA-256 (zalecane)
- Używany do obliczania skrótu w odpowiedziach SAML
- Powinien być zgodny z konfiguracją Twojego IdP

**Name ID Format**
- Domyślnie format adresu e-mail
- Określa sposób formatowania identyfikatorów użytkowników
- Typowe opcje: Email Address, Persistent, Transient

#### Szyfrowanie (opcjonalne)

**Private Key for Decryption**
- Wymagane tylko wtedy, gdy Twój IdP szyfruje asercje SAML
- Wklej swój klucz prywatny używany do odszyfrowania
- Większość wdrożeń nie wymaga szyfrowania asercji

### Zapisywanie konfiguracji

1. Sprawdź wszystkie ustawienia pod kątem poprawności
2. Kliknij **Save SAML Configuration**
3. System zweryfikuje Twoją konfigurację
4. Jeśli operacja się powiedzie, zobaczysz komunikat potwierdzający

### Kolejne kroki

Po zapisaniu konfiguracji SAML FastComments:

1. Skonfiguruj dostawcę tożsamości, korzystając z informacji Service Provider
2. Przetestuj przepływ uwierzytelniania
3. W razie potrzeby skonfiguruj role i uprawnienia użytkowników

Informacje Service Provider potrzebne do konfiguracji Twojego IdP zostaną wyświetlone po włączeniu SAML.