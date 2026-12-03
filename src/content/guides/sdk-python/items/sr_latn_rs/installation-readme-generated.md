### Instalacija sa GitHub-a

Instalirajte direktno sa release tag-a (preporučeno, potpuno reproduktivno):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Zakačite tag umesto grana kako bi build-ovi bili deterministički. Isti oblik radi i u `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Svaki označeni [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) takođe ima priložen izgrađeni wheel fajl ako preferirate direktnu instalaciju binarnog artefakta.

### Sadržaj biblioteke

Ova biblioteka sadrži dva modula: generisani API klijent i osnovnu Python biblioteku koja sadrži ručno pisane alate za lakši rad sa API-jem, uključujući podršku za SSO.

- [Dokumentacija API klijent biblioteke](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacija osnovne biblioteke, uključujući SSO primere](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Javni naspram zaštićeni API-ji

Za API klijent postoje tri klase: `DefaultApi`, `PublicApi` i `ModerationApi`. `DefaultApi` sadrži metode koje zahtevaju vaš API ključ, a `PublicApi` sadrži metode koje se mogu pozivati direktno iz pretraživača/mobilnog uređaja itd. bez autentifikacije. `ModerationApi` pruža opsežan skup API-ja za moderaciju uživo i brzu moderaciju. Svaka metoda `ModerationApi` prihvata `sso` parametar i može se autentifikovati putem SSO-a ili FastComments.com session kolačića.