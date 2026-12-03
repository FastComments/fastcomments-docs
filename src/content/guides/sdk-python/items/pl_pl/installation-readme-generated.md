### Instalacja z GitHub

Zainstaluj bezpośrednio z tagu wydania (zalecane, w pełni odtwarzalne):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Przypinaj tag zamiast gałęzi, aby buildy były deterministyczne. Ta sama forma działa w `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Każde otagowane [wydanie GitHub](https://github.com/FastComments/fastcomments-python/releases) zawiera również załączony zbudowany wheel, jeśli wolisz zainstalować artefakt binarny bezpośrednio.

### Zawartość biblioteki

Ta biblioteka zawiera dwa moduły: wygenerowanego klienta API oraz podstawową bibliotekę Pythona, która zawiera ręcznie pisane narzędzia ułatwiające pracę z API, w tym obsługę SSO.

- [Dokumentacja biblioteki klienta API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacja biblioteki podstawowej, w tym przykłady SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### API publiczne vs zabezpieczone

W przypadku klienta API istnieją trzy klasy: `DefaultApi`, `PublicApi` i `ModerationApi`. Klasa `DefaultApi` zawiera metody wymagające klucza API, a `PublicApi` zawiera metody, które mogą być wywoływane bezpośrednio z przeglądarki/urządzenia mobilnego itp. bez uwierzytelniania. Klasa `ModerationApi` zapewnia rozbudowany zestaw szybkich API do moderacji na żywo. Każda metoda `ModerationApi` przyjmuje parametr `sso` i może uwierzytelniać za pomocą SSO lub ciasteczka sesji FastComments.com.