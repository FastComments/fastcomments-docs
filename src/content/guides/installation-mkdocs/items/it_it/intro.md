Questa guida aggiunge il widget di commenti live di FastComments a un sito di documentazione realizzato con MkDocs.

MkDocs non include un sistema di commenti. Il widget viene aggiunto tramite l'impostazione `theme.custom_dir`, che sovrascrive i singoli template del tema da una cartella nel tuo progetto. Il tema installato non viene modificato.

Le istruzioni dipendono dal tema impostato in `mkdocs.yml`:

- Per Material for MkDocs (`name: material`), inizia con [Passo 1: Configura la cartella degli override](#mkdocs-material-step-1).
- Per i temi inclusi in MkDocs (`name: mkdocs` e `name: readthedocs`), consulta [Aggiungere commenti ai temi mkdocs e readthedocs](#mkdocs-built-in-themes).

I manutentori di Material for MkDocs hanno annunciato che il tema raggiungerà la fine del ciclo di vita il 5 maggio 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). I passi di questa guida si applicano alla versione 9.

Questa guida richiede un account FastComments. [Puoi creare un account qui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)