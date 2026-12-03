### Installer fra GitHub

Installer direkte fra et release-tag (anbefalet, fuldt reproducerbart):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Fastlås tagget frem for en branch, så builds er deterministiske. Samme form virker i `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Hvert taggede [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) har også en bygget wheel vedhæftet, hvis du foretrækker at installere en binær artefakt direkte.

### Bibliotekets indhold

Dette bibliotek indeholder to moduler: den genererede API-klient og core Python-biblioteket, som indeholder håndskrevne utilities, der gør det lettere at arbejde med API'en, herunder SSO-understøttelse.

- [API Client Library Docs](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Core Library Docs, Including SSO Examples](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Offentlige vs. sikrede API'er

For API-klienten er der tre klasser: `DefaultApi`, `PublicApi` og `ModerationApi`. `DefaultApi` indeholder metoder, der kræver din API-nøgle, og `PublicApi` indeholder metoder, der kan kaldes direkte fra en browser/mobil enhed/osv. uden autentificering. `ModerationApi` giver en omfattende suite af live- og hurtige moderations-API'er. Hver `ModerationApi`-metode accepterer en `sso`-parameter og kan autentificere via SSO eller en FastComments.com session-cookie.