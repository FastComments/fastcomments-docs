FastComments dolazi s trenirljivom detekcijom spama po zadanom.

Kako moderirate komentare i označavate ih kao **Spam**, ili označavate komentare automatski pronađene kao **Spam** kao **Not Spam**, sustav za detekciju spama učit će iz tih radnji kako bi točnije odredio što želite smatrati spamom.

Komentari označeni kao **Spam** neće se automatski odobriti, pa se neće prikazivati dok ih izričito ne označite kao **Not Spam**.

Detekciju spama možete onemogućiti na stranici Comment Moderation Settings.

### Različiti detektori spama

FastComments podržava tri načina detekcije spama:

1. Tradicionalni Naïve-Bayes klasifikator koji se kontinuirano trenira, a dijeli se među svim FastComments.com tenantima.
2. Tradicionalni Naïve-Bayes klasifikator koji se kontinuirano trenira, a **izoliran** je na vaš tenant.
3. Korištenje LLM-a (velikog jezičnog modela).

Svi imaju pristup dijeljenim i izoliranim Naïve-Bayes klasifikatorima.

Opcija LLM-a može se odabrati na stranici Comment Moderation Settings ako ste na Flex planu, koji se naplaćuje prema korištenim tokenima, ili na Unlimited planu, koji je uključuje.

### Faktor povjerenja

FastComments prilagođava spam filter za korisnika na temelju toga koliko je pouzdan za određenu stranicu.

Na primjer, ako su administratori prikvačili mnoge njihove komentare, vjerojatno su vrlo pouzdani korisnici. Ili, ako su dugo članovi stranice i imaju mnogo komentara, njihov faktor povjerenja također može biti visok.

### SSO

Komentari objavljeni od strane SSO korisnika mogu se smatrati spamom i provjeravat će se kao takvi. Izuzetak je ako SSO korisnik ima istu e-mail adresu kao tenant korisnik koji ima jednu ili više sljedećih dozvola:

- Account Owner
- Super Admin
- Comment Moderator Admin

SSO korisnici s ovim dozvolama neće imati komentare provjeravane na spam.

### Ponovljene poruke

FastComments će otkriti i spriječiti ponovljene poruke. Također će otkriti ponovljene poruke koje su vrlo slične kako bi spriječio spam. To se ne može onemogućiti jer sprječava zloupotrebu naše platforme. Ako imate visok faktor povjerenja, to se uzima u obzir prilikom sprječavanja ponovljenih poruka.