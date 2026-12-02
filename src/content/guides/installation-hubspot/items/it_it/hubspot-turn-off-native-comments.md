I commenti del blog HubSpot sono abilitati o disabilitati per ogni blog nelle impostazioni del blog. Disattivali prima di aggiungere FastComments, in modo che gli articoli non mostrino due moduli di commento.

1. Nel tuo account HubSpot, fai clic sull'icona delle impostazioni nella barra di navigazione in alto.
2. Nella barra laterale sinistra, vai su `Content` > `Blog`.
3. Se l'account ha più di un blog, seleziona il blog nel menu a discesa `Current view`.
4. Fai clic sulla scheda `Comments`.
5. Disattiva l'interruttore `Turn on commenting`.
6. Fai clic su `Save`.

La modifica delle impostazioni del blog richiede il permesso Website settings in HubSpot.

I template degli articoli del blog HubSpot generano il modulo dei commenti nativo all'interno di un blocco `{% if group.allow_comments %}`, quindi il modulo di commento nativo non viene più visualizzato una volta disattivati i commenti per il blog.