Notifikacije se mogu isključiti na nekoliko načina. Ako vaš nalog upravlja FastComments.com, a ne putem SSO-a, možete konfigurisati svoje
notifikacije putem [Notifications Settings stranice](https://fastcomments.com/auth/my-account/edit-notifications).

Ovde možete konfigurisati notifikacije za odgovore na komentare i spominjanja, učestalost notifikacija (svakog minuta, na svaki sat ili dnevno), učestalost notifikacija o pretplatama (svakog minuta, na svaki sat ili dnevno), kao i bilo koje notifikacije uopšte. Ako ste administrator sajta ili
moderator, imaćete i posebno podešavanje **Admin Notification Frequency** koje kontroliše koliko često dobijate imejlove o novim komentarima na vašem sajtu (podrazumevano na svaki sat), kao i opciju konfigurisanja učestalosti Digest Email-a.

Ako pretplata na stranicu šalje veliki broj imejlova, poslaćemo vam imejl najviše jednom nedeljno u kojem vas pitamo da li i dalje želite tu učestalost. Link u tom imejlu vodi na Notifications Settings stranicu gde možete promeniti podešavanje. Za korisnike koji se upravljaju putem SSO-a, link otvara stranicu gde mogu promeniti učestalost svake od svojih pretplata na stranice, ili se odjaviti sa stranice, bez FastComments.com naloga.

Pored toga, svaki imejl sadrži link za odjavu. Za notifikacije o odgovorima na komentare, imejl sadrži link za **odjavu notifikacija za taj komentar**.

Notifikacije će takođe imati link za odjavu radi njihovog isključivanja, kao i odgovarajuće imejl hedere.

Linkovi za odjavu u imejlovima mogu biti uklonjeni na zahtev za datim tenant-om. Pored toga, link može biti prilagođen po domenu na [My Domains](https://fastcomments.com/auth/my-account/configure-domains) stranici pod **Show Advanced Options**, ili pomoću `footerUnsubscribeURL` na [DomainConfig](/guide-api.html#domain-config-structure). SSO korisnici se direktno šalju na taj URL. Drugi korisnici, kao što su gostujući komentatori, prvo se odjavljuju od strane FastComments-a, a zatim se preusmeravaju na taj URL, tako da se potvrda može prikazati na vašem sopstvenom sajtu.