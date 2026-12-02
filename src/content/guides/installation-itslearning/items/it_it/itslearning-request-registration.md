Uno strumento LTI 1.3 che non è già presente nella libreria App di itslearning deve essere registrato da itslearning. La documentazione per sviluppatori di itslearning descrive due percorsi:

- Registrazione nella libreria App. itslearning aggiunge uno strumento alla sua libreria App globale quando un cliente in comune lo richiede. La richiesta passa attraverso l'ufficio itslearning locale.
- Registrazione solo per il sito. La possibilità di registrare la propria app solo per il proprio sito può essere abilitata dal supporto itslearning locale.

Contatta il tuo referente del supporto itslearning, richiedi uno di questi percorsi per FastComments e fornisci i valori indicati di seguito.

#### Configurazione dello strumento FastComments

itslearning richiede al fornitore dello strumento questi valori:

| Campo itslearning | Valore FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Livello di privacy

Il livello di privacy di itslearning per uno strumento è impostato per impostazione predefinita su Anonymous. Richiedi un livello di privacy che invii il nome e l'email dell'utente. FastComments utilizza il nome come nome visualizzato del commentatore e l'email per le notifiche. Quando non viene inviato alcun nome, i commentatori vengono mostrati come "LMS User".

#### Deployment ID

itslearning può generare un Deployment ID per ogni sito cliente oppure utilizzare un unico Deployment ID globale per lo strumento. Richiedi un Deployment ID per il tuo sito.

#### Valori restituiti da itslearning

Dopo la registrazione, itslearning fornisce:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Conserva questi valori per il passaggio successivo.