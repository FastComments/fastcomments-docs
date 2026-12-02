Narzędzie LTI 1.3, które nie znajduje się jeszcze w bibliotece aplikacji itslearning, musi zostać zarejestrowane przez itslearning. Dokumentacja dla deweloperów itslearning opisuje dwie ścieżki:

- Rejestracja w bibliotece aplikacji. itslearning dodaje narzędzie do swojej globalnej biblioteki aplikacji, gdy wspólny klient o to poprosi. Wniosek przechodzi przez lokalne biuro itslearning.
- Rejestracja tylko dla danej strony. Możliwość zarejestrowania własnej aplikacji tylko dla własnej strony może zostać włączona przez lokalne wsparcie itslearning.

Skontaktuj się ze swoim opiekunem wsparcia itslearning, poproś o jedną z tych ścieżek dla FastComments i podaj poniższe wartości.

#### Konfiguracja narzędzia FastComments

itslearning prosi dostawcę narzędzia o następujące wartości:

| Pole itslearning | Wartość FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Poziom prywatności

Domyślny poziom prywatności narzędzia w itslearning to Anonymous. Poproś o poziom prywatności, który przesyła imię i adres e-mail użytkownika. FastComments używa imienia jako nazwy wyświetlanej komentującego, a adresu e-mail do powiadomień. Gdy imię nie jest przesyłane, komentujący są wyświetlani jako "LMS User".

#### Deployment ID

itslearning może wygenerować Deployment ID dla każdej strony klienta lub użyć jednego globalnego Deployment ID dla narzędzia. Poproś o Deployment ID dla swojej strony.

#### Wartości zwracane przez itslearning

Po rejestracji itslearning udostępnia:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Zachowaj te wartości na potrzeby następnego kroku.