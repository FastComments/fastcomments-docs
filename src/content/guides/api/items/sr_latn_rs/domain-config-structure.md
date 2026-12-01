Objekat `DomainConfig` predstavlja konfiguraciju za domen za jednog tenanta.

Struktura objekta `DomainConfig` je sledeća:

[inline-code-attrs-start title = 'Struktura Domain Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Domen, ne URL, kao "fastcomments.com" ili "www.example.com". Poddomen može biti uključen ako je poželjno ograničavanje na poddomen. Maksimalno 1000 znakova. **/
    domain: string
    /** From-Name koji se koristi prilikom slanja emailova. **/
    emailFromName?: string
    /** From-Email koji se koristi prilikom slanja emailova. Osigurajte da je SPF podešen tako da dozvoljava mail.fastcomments.com da šalje emailove u ime domena korišćenog u ovom atributu. **/
    emailFromEmail?: string
    /** READONLY. Kada je objekat kreiran. **/
    createdAt: string
    /** Logo vezan za ovaj domen. Koristi se u emailovima. Koristite HTTPS. **/
    logoSrc?: string
    /** Manji logo vezan za ovaj domen. Koristite HTTPS. **/
    logoSrc100px?: string
    /** URL za odjavu pretplate koji se koristi u podnožju svakog poslatog emaila. Mora biti https, na jednom od vaših konfigurisanih domena ili poddomenu jednog od njih. Podržava promenljivu "[userId]". SSO korisnici se direktno vode na nju. Ostale korisnike FastComments prvo odjavljuje, a zatim ih preusmerava na nju. Vidite "For Email Customization" ispod. **/
    footerUnsubscribeURL?: string
    /** Zagavlja koja se koriste u svakom poslatom emailu. Korisno na primer za postavljanje zagavlja vezanih za odjavu pretplate radi poboljšanja isporuke. List-Unsubscribe unos podržava promenljivu "[userId]" i koristi se samo za SSO korisnike. **/
    emailHeaders?: Record<string, string>
    /** Onemogućava sve linkove za odjavu pretplate. Ne preporučuje se, može negativno uticati na stope isporuke. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM konfiguracija. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura DKIM Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Ime domena u vašem DKIM zapisu. **/
    domainName: string
    /** DKIM key selector koji se koristi. **/
    keySelector: string
    /** Javni ključ, u PEM formatu. Vraća se u GET odgovorima. **/
    publicKey: string
    /** @deprecated Više se ne vraća u API odgovorima. Prihvata se pri upisu radi kompatibilnosti unazad. **/
    privateKey?: string
}
[inline-code-end]

### Za autentifikaciju

Konfiguracija domena se koristi za određivanje koja sajtova mogu da hostuju FastComments vidžet za vaš nalog. Ovo je osnovni oblik
autentifikacije, što znači da dodavanje ili uklanjanje bilo koje Domain Configuration može uticati na dostupnost vaše FastComments instalacije
u produkciji.

Ne uklanjajte i ne ažurirajte svojstvo `domain` za `Domain Config` domena koji je trenutno u upotrebi, osim ako je namera da se taj domen onemogući.

Ovo ima isto ponašanje kao uklanjanje domena sa [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Takođe napomenite da uklanjanje domena iz `My Domains` UI-ja uklanja svu odgovarajuću konfiguraciju za taj domen koja je možda dodata putem ovog UI-ja.

### Za prilagođavanje emailova

Link za odjavu pretplate u podnožju emaila, kao i funkcija one-click-unsubscribe koju nude mnogi email klijenti, mogu se konfigurisati putem ovog API-ja definisanjem `footerUnsubscribeURL` i `emailHeaders`, respektivno.

`footerUnsubscribeURL` se takođe može postaviti i bez API-ja, na stranici [My Domains](https://fastcomments.com/auth/my-account/configure-domains) pod **Show Advanced Options**, u sekciji **Unsubscribe Page** za svaki domen.

`footerUnsubscribeURL` mora biti `https://` URL čiji je host jedan od vaših konfigurisanih domena ili poddomen jednog od njih. Na primer, ako je `example.com` konfigurisan, `https://example.com/unsubscribed` i `https://www.example.com/unsubscribed` su oba dozvoljena. Ostali URL-ovi se odbijaju sa greškom `footer-unsubscribe-url-invalid`.

Ponašanje `footerUnsubscribeURL` zavisi od korisnika koji prima email:

- **SSO korisnici** se direktno vode na vaš URL, gde je `[userId]` zamenjen njihovim SSO korisničkim id-jem. Vaš sajt je odgovoran za njihovu odjavu, na primer postavljanjem `optedInNotifications` na `false` na `SSOUser` putem API-ja.
- **Svi ostali korisnici**, poput gostujućih komentatora, prvo se vode na FastComments, jer samo FastComments može da verifikuje njihov zahtev. FastComments ih odjavljuje sa svih emailova sa obaveštenjima o komentarima, a zatim ih preusmerava na vaš URL, tako da možete prikazati potvrdu na svom sajtu. Prijava nije potrebna. Ako je link istekao, FastComments prikazuje svoju stranicu sa greškom umesto preusmeravanja.

One-click unsubscribe iz email klijenata i dalje radi za svakog korisnika. Korisnici koji nisu SSO korisnici uvek dobijaju FastComments zagavlja `List-Unsubscribe` i `List-Unsubscribe-Post`, čak i ako `emailHeaders` definiše svoja, pošto vaš endpoint nema načina da verifikuje njihove zahteve. Email klijenti šalju one-click zahteve u pozadini, pa se oni nikada ne preusmeravaju.

### Za DKIM

Nakon što definišete svoje DKIM DNS zapise, jednostavno ažurirajte DomainConfig sa vašom DKIM konfiguracijom koristeći definisanu strukturu.