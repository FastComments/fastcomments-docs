Document360 ha un'impostazione facoltativa di Content Security Policy (CSP) che limita quali risorse esterne il sito della knowledge base può caricare. Se è abilitata, aggiungi i domini FastComments alla policy. Se non è abilitata, non è richiesta alcuna modifica.

1. Nel portale della knowledge base, vai su `Settings` > `Knowledge base site` > `Security`.
2. Aggiungi `https://cdn.fastcomments.com` al campo `Script source`.
3. Aggiungi `https://fastcomments.com` al campo `Frame source`.
4. Fai clic su `Save`.

Separa più domini in un campo con delle virgole.

Per gli account FastComments nella regione UE, usa `https://cdn-eu.fastcomments.com` e `https://eu.fastcomments.com` al loro posto.

Se il widget non appare, apri la console per sviluppatori del browser su una pagina di un articolo e controlla la presenza di messaggi che menzionano `Content-Security-Policy`.