### Instalacja z GitHub

Zainstaluj bezpośrednio z tagu wydania (zalecane, w pełni odtwarzalne):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Przypinaj tag zamiast gałęzi, aby buildy były deterministyczne. Ta sama forma działa w `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Każde otagowane [wydanie GitHub](https://github.com/FastComments/fastcomments-python/releases) ma również dołączony zbudowany plik wheel, jeśli wolisz zainstalować artefakt binarny bezpośrednio.

### Zawartość biblioteki

Ta biblioteka zawiera dwa moduły: wygenerowanego klienta API oraz podstawową bibliotekę Python, która zawiera narzędzia pisane ręcznie, ułatwiające pracę z API, w tym obsługę SSO.

- [Dokumentacja biblioteki klienta API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacja biblioteki podstawowej, w tym przykłady SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### API publiczne vs zabezpieczone

W przypadku klienta API istnieją trzy klasy: `DefaultApi`, `PublicApi` i `ModerationApi`. `DefaultApi` zawiera metody wymagające Twojego klucza API, a `PublicApi` zawiera metody, które mogą być wywoływane bezpośrednio z przeglądarki/urządzenia mobilnego itp. bez uwierzytelniania. `ModerationApi` zapewnia rozbudowany zestaw szybkich API do moderacji na żywo. Każda metoda `ModerationApi` przyjmuje parametr `sso` i może uwierzytelniać za pomocą SSO lub ciasteczka sesji FastComments.com.