### Installazione da GitHub

Installare direttamente da un tag di release (consigliato, completamente riproducibile):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Fissare il tag anziché un branch, in modo che le build siano deterministiche. La stessa forma funziona in `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Ogni [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) con tag ha anche un wheel compilato allegato, se preferisci installare direttamente un artefatto binario.

### Contenuti della Libreria

Questa libreria contiene due moduli: il client API generato e la libreria Python core, che contiene utilità scritte a mano per semplificare il lavoro con l'API, incluso il supporto SSO.

- [Documentazione della Libreria Client API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Documentazione della Libreria Core, Inclusi Esempi SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### API Pubbliche vs API Protette

Per il client API esistono tre classi: `DefaultApi`, `PublicApi` e `ModerationApi`. La `DefaultApi` contiene metodi che richiedono la tua API key, mentre la `PublicApi` contiene metodi che possono essere chiamati direttamente da un browser/dispositivo mobile/ecc senza autenticazione. La `ModerationApi` fornisce un'ampia suite di API di moderazione live e veloci. Ogni metodo di `ModerationApi` accetta un parametro `sso` e può autenticarsi tramite SSO o un cookie di sessione di FastComments.com.