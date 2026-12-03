### Installation von GitHub

Direkt von einem Release-Tag installieren (empfohlen, vollständig reproduzierbar):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Verwenden Sie den Tag statt eines Branches, damit Builds deterministisch sind. Dieselbe Form funktioniert in `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Jeder getaggte [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) enthält außerdem ein gebautes Wheel als Anhang, falls Sie ein binäres Artefakt direkt installieren möchten.

### Bibliotheksinhalte

Diese Bibliothek enthält zwei Module: den generierten API-Client und die Kern-Python-Bibliothek, die handgeschriebene Hilfsfunktionen enthält, um die Arbeit mit der API zu erleichtern, einschließlich SSO-Unterstützung.

- [API-Client-Bibliothek Dokumentation](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Kernbibliothek Dokumentation, einschließlich SSO-Beispielen](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Öffentliche vs. gesicherte APIs

Für den API-Client gibt es drei Klassen: `DefaultApi`, `PublicApi` und `ModerationApi`. Die `DefaultApi` enthält Methoden, die Ihren API-Schlüssel erfordern, und die `PublicApi` enthält Methoden, die direkt von einem Browser/Mobilgerät/etc. ohne Authentifizierung aufgerufen werden können. Die `ModerationApi` bietet eine umfangreiche Suite von Live- und schnellen Moderations-APIs. Jede `ModerationApi`-Methode akzeptiert einen `sso`-Parameter und kann sich über SSO oder ein FastComments.com-Session-Cookie authentifizieren.