Podrazumevano, FastComments dolazi sa obučivom detekcijom spama.

Kako moderišete komentare i označavate ih kao **Spam**, ili označavate komentare automatski pronađene kao **Spam** kao **Not Spam**, sistem za detekciju spama će učiti iz ovih radnji kako bi preciznije odredio šta želite da bude spam.

Komentari označeni kao **Spam** neće biti automatski odobreni, tako da se neće prikazivati dok eksplicitno ne budu označeni kao **Not Spam**.

Detekcija spama se može onemogućiti preko stranice Comment Moderation Settings.

### Različiti detektori spama

FastComments podržava tri načina detekcije spama:

1. Tradicionalni Naïve-Bayes klasifikator koji se kontinuirano obučava, i koji je deljen među svim FastComments.com tenantima.
2. Tradicionalni Naïve-Bayes klasifikator koji se kontinuirano obučava, i koji je **izolovan** na vaš tenant.
3. Korišćenje LLM-a (model velikog jezika).

Svi imaju pristup deljenim i izolovanim Naïve-Bayes klasifikatorima.

LLM opcija se može izabrati na stranici Comment Moderation Settings ako ste na Flex planu, koji se naplaćuje na osnovu potrošenih tokena, ili na Unlimited planu, koji je uključuje.

### Faktor poverenja

FastComments prilagođava spam filter za korisnika na osnovu toga koliko je pouzdan za dati sajt.

Na primer, ako su administratori zakačili mnogo njihovih komentara, onda je verovatno veoma pouzdan korisnik. Ili, ako je dugo član sajta i ima mnogo komentara, njegov faktor poverenja takođe može biti visok.

### SSO

Komentari objavljeni od strane SSO korisnika mogu se smatrati spamom i biće provereni kao takvi. Izuzetak je ako SSO korisnik
ima istu imejl adresu kao tenant korisnik koji ima jednu ili više sledećih dozvola:

- Account Owner
- Super Admin
- Comment Moderator Admin

SSO korisnici sa ovim dozvolama neće imati komentare proveravane za spam.

### Ponovljene poruke

FastComments će detektovati i sprečiti ponovljene poruke. Takođe će detektovati ponovljene poruke koje su vrlo slične, kako bi pomogao u sprečavanju spama. Ovo se ne može
onemogućiti jer sprečava zloupotrebu naše platforme. Ako imate visok faktor poverenja, to se uzima u obzir prilikom sprečavanja ponovljenih poruka.