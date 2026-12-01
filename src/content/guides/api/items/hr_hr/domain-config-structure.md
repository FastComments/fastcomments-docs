Objekt `DomainConfig` predstavlja konfiguraciju za domenu za jednog stanara (tenant).

Struktura objekta `DomainConfig` je sljedeća:

[inline-code-attrs-start title = 'Struktura konfiguracije domene'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Domena, ne URL, poput "fastcomments.com" ili "www.example.com". Poddomena može biti uključena ako je željeno ograničavanje na poddomenu. Maksimalno 1000 znakova. **/
    domain: string
    /** Ime pošiljatelja (From-Name) koje se koristi prilikom slanja e-pošte. **/
    emailFromName?: string
    /** Adresa pošiljatelja (From-Email) koja se koristi prilikom slanja e-pošte. Osigurajte da je SPF postavljen tako da mail.fastcomments.com smije slati e-poštu u ime domene korištene u ovom atributu. **/
    emailFromEmail?: string
    /** SAMO ZA ČITANJE. Kada je objekt stvoren. **/
    createdAt: string
    /** Logotip povezan s ovom domenom. Koristi se u e-pošti. Koristite HTTPS. **/
    logoSrc?: string
    /** Manji logotip povezan s ovom domenom. Koristite HTTPS. **/
    logoSrc100px?: string
    /** URL za odjavu pretplate koji se koristi u podnožju svake poslane e-pošte. Mora biti https, na jednoj od vaših konfiguriranih domena ili poddomeni jedne od njih. Podržava varijablu "[userId]". SSO korisnici se vode izravno na nju. Ostali korisnici prvo odjavljuje FastComments, a zatim se preusmjeravaju na nju. Pogledajte "Za prilagodbu e-pošte" u nastavku. **/
    footerUnsubscribeURL?: string
    /** Zaglavlja koja se koriste u svakoj poslanoj e-pošti. Korisno npr. za postavljanje zaglavlja vezanih uz odjavu pretplate radi poboljšanja isporuke. Unos List-Unsubscribe podržava varijablu "[userId]" i koristi se samo za SSO korisnike. **/
    emailHeaders?: Record<string, string>
    /** Onemogućuje sve poveznice za odjavu pretplate. Nije preporučljivo, može naškoditi stopama isporuke. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM konfiguracija. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura DKIM konfiguracije'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Naziv domene u vašem DKIM zapisu. **/
    domainName: string
    /** DKIM ključni selektor koji se koristi. **/
    keySelector: string
    /** Javni ključ, u PEM formatu. Vraća se u GET odgovorima. **/
    publicKey: string
    /** @deprecated Više se ne vraća u API odgovorima. Prihvaća se pri zapisivanju radi kompatibilnosti unatrag. **/
    privateKey?: string
}
[inline-code-end]

### Za autentifikaciju

Konfiguracija domene koristi se za određivanje koja web-mjesta mogu hostirati FastComments widget za vaš račun. To je osnovni oblik
autentifikacije, što znači da dodavanje ili uklanjanje bilo koje konfiguracije domene može utjecati na dostupnost vaše FastComments instalacije
u produkciji.

Ne uklanjajte niti ažurirajte svojstvo `domain` u `Domain Config` za domenu koja je trenutno u upotrebi, osim ako je namjera onemogućiti tu domenu.

Ovo ima isto ponašanje kao uklanjanje domene s [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Također imajte na umu da će uklanjanje domene iz sučelja `My Domains` ukloniti svu odgovarajuću konfiguraciju za tu domenu koja je možda dodana putem ovog sučelja.

### Za prilagodbu e-pošte

Poveznica za odjavu pretplate u podnožju e-pošte, kao i značajka odjave jednim klikom koju nude mnogi klijenti za e-poštu, mogu se konfigurirati putem ovog API-ja definiranjem `footerUnsubscribeURL` i `emailHeaders`, redom.

`footerUnsubscribeURL` može se postaviti i bez API-ja, na stranici [My Domains](https://fastcomments.com/auth/my-account/configure-domains) pod **Show Advanced Options**, u odjeljku **Unsubscribe Page** za svaku domenu.

`footerUnsubscribeURL` mora biti `https://` URL čiji je host jedna od vaših konfiguriranih domena ili poddomena jedne od njih. Na primjer, ako je `example.com` konfiguriran, `https://example.com/unsubscribed` i `https://www.example.com/unsubscribed` su oba dopuštena. Ostali URL-ovi se odbijaju s kodom greške `footer-unsubscribe-url-invalid`.

Ponašanje `footerUnsubscribeURL` ovisi o korisniku koji prima e-poštu:

- **SSO korisnici** vode se izravno na vaš URL, pri čemu je `[userId]` zamijenjen njihovim SSO korisničkim ID-om. Vaše web-mjesto je odgovorno za njihovu odjavu, npr. postavljanjem `optedInNotifications` na `false` na `SSOUser` putem API-ja.
- **Svi ostali korisnici**, poput gostujućih komentatora, prvo se vode na FastComments, jer samo FastComments može potvrditi njihov zahtjev. FastComments ih odjavljuje sa svih e-poruka s obavijestima o komentarima, a zatim ih preusmjerava na vaš URL, tako da možete prikazati potvrdu na vlastitom web-mjestu. Prijava nije potrebna. Ako je poveznica istekla, FastComments umjesto preusmjeravanja prikazuje vlastitu stranicu greške.

Odjava pretplate jednim klikom iz klijenata za e-poštu i dalje radi za svakog korisnika. Korisnici koji nisu SSO korisnici uvijek dobivaju FastComments zaglavlja `List-Unsubscribe` i `List-Unsubscribe-Post`, čak i ako `emailHeaders` definira vlastita, jer vaša krajnja točka nema načina potvrditi njihove zahtjeve. Klijenti za e-poštu šalju zahtjeve jednim klikom u pozadini, pa se oni nikada ne preusmjeravaju.

### Za DKIM

Nakon definiranja vaših DKIM DNS zapisa, jednostavno ažurirajte DomainConfig s vašom DKIM konfiguracijom koristeći definiranu strukturu.