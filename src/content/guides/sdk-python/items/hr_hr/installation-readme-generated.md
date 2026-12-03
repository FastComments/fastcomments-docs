### Instalacija s GitHuba

Instalirajte izravno s oznake izdanja (preporučeno, potpuno reproducibilno):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Koristite oznaku umjesto grane kako bi buildovi bili deterministički. Isti oblik radi i u `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Svako označeno [GitHub izdanje](https://github.com/FastComments/fastcomments-python/releases) ima i priloženu izgrađenu wheel datoteku ako radije instalirate binarni artefakt izravno.

### Sadržaj biblioteke

Ova biblioteka sadrži dva modula: generirani API klijent i core Python biblioteku koja sadrži ručno pisane pomoćne funkcije za lakši rad s API-jem, uključujući podršku za SSO.

- [Dokumentacija API klijentske biblioteke](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacija core biblioteke, uključujući SSO primjere](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Javni naspram osiguranih API-ja

Za API klijent postoje tri klase: `DefaultApi`, `PublicApi` i `ModerationApi`. `DefaultApi` sadrži metode koje zahtijevaju vaš API ključ, a `PublicApi` sadrži metode koje se mogu pozivati izravno iz preglednika/mobilnog uređaja itd. bez autentifikacije. `ModerationApi` pruža opsežan skup API-ja za brzu moderaciju u stvarnom vremenu. Svaka metoda `ModerationApi` prihvaća `sso` parametar i može se autentificirati putem SSO-a ili FastComments.com kolačića sesije.