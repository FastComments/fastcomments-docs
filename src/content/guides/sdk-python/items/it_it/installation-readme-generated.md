### Installazione da GitHub

Installa direttamente da un tag di release (consigliato, completamente riproducibile):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Fissa il tag piuttosto che un branch così le build sono deterministiche. La stessa forma funziona in `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Ogni [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) con tag ha anche una wheel già compilata allegata, se preferisci installare direttamente un artefatto binario.

### Contenuti della Libreria

Questa libreria contiene due moduli: il client API generato e la libreria Python core che contiene utilità scritte a mano per facilitare l'uso dell'API, incluso il supporto SSO.

- [Documentazione della Libreria Client API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Documentazione della Libreria Core, Inclusi Esempi SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### API Pubbliche vs Protette

Per il client API esistono tre classi: `DefaultApi`, `PublicApi` e `ModerationApi`. La `DefaultApi` contiene metodi che richiedono la tua API key, mentre la `PublicApi` contiene metodi che possono essere invocati direttamente da un browser/dispositivo mobile/ecc senza autenticazione. La `ModerationApi` fornisce un'ampia suite di API di moderazione live e veloci. Ogni metodo di `ModerationApi` accetta un parametro `sso` e può autenticarsi tramite SSO o un cookie di sessione di FastComments.com.