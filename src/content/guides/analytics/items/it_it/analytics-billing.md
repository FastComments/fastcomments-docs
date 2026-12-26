Qualsiasi metrica per cui potresti essere soggetto a limiti di frequenza o addebiti viene riportata nella [Pagina di Analisi della Fatturazione](https://fastcomments.com/auth/my-account/analytics/billing).

Alcune metriche di esempio che vengono tracciate:

- Caricamenti di Pagina (per il mese corrente)
- Crediti API (per il mese corrente)
- Nuovi Commenti Memorizzati (per il mese corrente)
- Utenti Tenant
- Utenti SSO (utenti SSO regolari senza permessi di amministratore/moderatore)
- Amministratori SSO (utenti SSO con flag `isAccountOwner` o `isAdminAdmin` - fatturati separatamente dagli utenti SSO regolari)
- Moderatori SSO (utenti SSO con flag `isCommentModeratorAdmin` - fatturati separatamente dagli utenti SSO regolari)
- Moderatori
- Domini

Per i piani fissi (`Creators` e `Pro`, e `Mini`, `Plus` e `Business` per gli account che li hanno), queste metriche servono semplicemente come guida per sapere se sei vicino o hai raggiunto i limiti del tuo account. Il piano `Unlimited` non ha limiti, quindi mostrano solo il tuo utilizzo.

Per il piano `Flex`, questa pagina mostrerà una ripartizione dei costi dell'utilizzo attuale per la fattura **successiva**. Questo rende facile capire come
verrai fatturato prima che accada. Puoi vedere le fatture passate in [Cronologia Fatturazione](https://fastcomments.com/auth/my-account/billing-history). Come viene conteggiata ogni voce, e quando la fattura viene addebitata, è spiegato nella [Guida alla Fatturazione](/guide-billing.html#how-flex-usage-is-measured).

Le metriche `Page Loads`, `API Credits` e `New Comments Stored` potrebbero non essere aggiornate fino a un minuto. Le altre metriche sono in tempo reale.

Queste informazioni vengono memorizzate su base mensile per un anno, o fino a quando non elimini il tuo tenant, per scopi storici, ma l'interfaccia utente mostrerà solo il periodo corrente.