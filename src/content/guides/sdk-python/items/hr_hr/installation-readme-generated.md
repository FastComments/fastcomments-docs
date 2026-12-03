### Instalacija s GitHuba

Instalirajte izravno iz release taga (preporučeno, potpuno reproducibilno):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Zaključajte tag umjesto grane kako bi buildovi bili deterministički. Isti oblik radi i u `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Svaki označeni [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) također ima priloženu izgrađenu wheel datoteku ako preferirate izravnu instalaciju binarnog artefakta.

### Sadržaj biblioteke

Ova biblioteka sadrži dva modula: generirani API klijent i osnovnu Python biblioteku koja sadrži ručno pisane pomoćne funkcije za lakši rad s API-jem, uključujući podršku za SSO.

- [Dokumentacija API klijentske biblioteke](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacija osnovne biblioteke, uključujući SSO primjere](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Javni vs. osigurani API-ji

Za API klijent postoje tri klase: `DefaultApi`, `PublicApi` i `ModerationApi`. `DefaultApi` sadrži metode koje zahtijevaju vaš API ključ, a `PublicApi` sadrži metode koje se mogu izvršavati izravno iz preglednika/mobilnog uređaja itd. bez autentifikacije. `ModerationApi` pruža opsežan skup API-ja za moderaciju uživo i brzu moderaciju. Svaka metoda `ModerationApi` prihvaća `sso` parametar i može se autentificirati putem SSO-a ili FastComments.com session kolačića.