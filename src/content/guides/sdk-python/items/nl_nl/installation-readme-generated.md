### Installeren vanaf GitHub

Installeer direct vanaf een release-tag (aanbevolen, volledig reproduceerbaar):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Pin de tag in plaats van een branch zodat builds deterministisch zijn. Dezelfde vorm werkt in `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Elke getagde [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) heeft ook een gebouwde wheel als bijlage als je liever direct een binair artifact installeert.

### Inhoud van de Library

Deze library bevat twee modules: de gegenereerde API-client en de core Python library die handgeschreven utilities bevat om het werken met de API eenvoudiger te maken, inclusief SSO-ondersteuning.

- [API Client Library Documentatie](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Core Library Documentatie, Inclusief SSO-voorbeelden](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Publieke vs Beveiligde API's

Voor de API-client zijn er drie klassen: `DefaultApi`, `PublicApi` en `ModerationApi`. De `DefaultApi` bevat methodes die je API-sleutel vereisen, en `PublicApi` bevat methodes die direct vanuit een browser/mobiel apparaat/enz. zonder authenticatie aangeroepen kunnen worden. De `ModerationApi` biedt een uitgebreide suite aan live en snelle moderatie-API's. Elke `ModerationApi`-methode accepteert een `sso`-parameter en kan authenticeren via SSO of een FastComments.com-sessiecookie.