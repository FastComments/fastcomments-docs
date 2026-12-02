itslearning è certificata da 1EdTech come piattaforma LTI Advantage Complete. La certificazione copre LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 e Assignment and Grade Services 2.0. Consulta l'[elenco delle certificazioni 1EdTech per itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning non documenta LTI Dynamic Registration, quindi l'URL di registrazione generato nella <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">pagina di configurazione LTI 1.3</a> di FastComments non viene utilizzato per itslearning. La connessione viene configurata manualmente scambiando i valori di configurazione:

1. Richiedi la registrazione all'assistenza di itslearning e fornisci loro gli endpoint di FastComments.
2. itslearning restituisce un Client ID, un Deployment ID e i propri endpoint della piattaforma.
3. L'assistenza di FastComments registra questi valori sul tuo account FastComments.
4. Un amministratore di sistema aggiunge l'app FastComments in **Administration** > **Manage apps**.
5. Gli insegnanti aggiungono FastComments ai piani di corso.

Ogni elemento FastComments in un corso ha il proprio thread di commenti, identificato dall'ID del resource link LTI.