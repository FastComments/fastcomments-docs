FastComments ima privzeto vključeno usposobljivo zaznavanje neželene pošte (spam).

Ko moderirate komentarje in jih označite kot **Spam**, ali pa komentarje, ki jih je sistem samodejno zaznal kot **Spam**, označite kot **Not Spam**, se sistem za zaznavanje neželene pošte uči iz teh dejanj, da bolj natančno določi, kaj želite, da se šteje za spam.

Komentarji, označeni kot **Spam**, ne bodo samodejno odobreni, zato se ne bodo prikazali, dokler jih izrecno ne označite kot **Not Spam**.

Zaznavanje neželene pošte lahko onemogočite na strani Comment Moderation Settings.

### Različni detektorji neželene pošte

FastComments podpira tri načine zaznavanja neželene pošte:

1. Tradicionalni Naïve-Bayes klasifikator, ki se nenehno usposablja in je v skupni rabi med vsemi najemniki FastComments.com.
2. Tradicionalni Naïve-Bayes klasifikator, ki se nenehno usposablja in je **izoliran** na vašega najemnika.
3. Uporaba LLM (velikega jezikovnega modela).

Do skupnega in izoliranega Naïve-Bayes klasifikatorja imajo dostop vsi.

Možnost LLM je mogoče izbrati na strani Comment Moderation Settings, če ste na paketu Flex, ki se obračunava na podlagi porabljenih žetonov, ali na paketu Unlimited, ki jo vključuje.

### Dejavnik zaupanja

FastComments prilagodi filter neželene pošte za uporabnika glede na to, koliko je zaupanja vreden za dano spletno stran.

Na primer, če so administratorji pripeli veliko njegovih komentarjev, je verjetno zelo zaupanja vreden uporabnik. Ali pa, če je že dolgo član spletnega strani in ima veliko komentarjev, je lahko tudi njegov dejavnik zaupanja visok.

### SSO

Komentarje, objavljene s strani SSO uporabnikov, je mogoče šteti za neželeno pošto in bodo ustrezno preverjeni. Izjema je, če ima SSO uporabnik isti e-poštni naslov kot najemniški uporabnik z enim ali več naslednjimi dovoljenji:

- Account Owner
- Super Admin
- Comment Moderator Admin

Komentarji SSO uporabnikov s temi dovoljenji ne bodo preverjeni za neželeno pošto.

### Ponavljajoča se sporočila

FastComments bo zaznal in preprečil ponavljajoča se sporočila. Zaznal bo tudi ponavljajoča se sporočila, ki so si zelo podobna, da pomaga preprečiti neželeno pošto. Tega ni mogoče onemogočiti, saj preprečuje zlorabo naše platforme. Če imate visok dejavnik zaupanja, se to upošteva pri preprečevanju ponavljajočih se sporočil.