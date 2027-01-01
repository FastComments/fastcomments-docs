Questa guida aggiunge il widget di commenti live di FastComments agli articoli di un sito realizzato con Pelican.

Pelican genera pagine statiche e non memorizza i commenti. Il suo tema predefinito, `notmyidea`, ha il supporto integrato per Disqus. Se il tuo sito lo utilizza, consulta [Rimuovere i commenti Disqus](#pelican-remove-disqus).

Il metodo in questa guida utilizza l'impostazione `THEME_TEMPLATES_OVERRIDES` di Pelican per estendere il template degli articoli del tema da una cartella nel tuo progetto. Il tema installato non viene modificato, quindi la modifica viene mantenuta quando il tema viene aggiornato.

Questa guida richiede un account FastComments. [Puoi creare un account qui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)