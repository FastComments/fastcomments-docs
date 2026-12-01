Objekt `DomainConfig` predstavlja konfiguracijo domene za najemnika (tenant).

Struktura objekta `DomainConfig` je naslednja:

[inline-code-attrs-start title = 'Struktura konfiguracije domene'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Domena, ne URL, kot "fastcomments.com" ali "www.example.com". Poddomena lahko vključena, če je željena omejitev na poddomeno. Največ 1000 znakov. **/
    domain: string
    /** Ime pošiljatelja (From-Name), uporabljeno pri pošiljanju e-pošte. **/
    emailFromName?: string
    /** E-poštni naslov pošiljatelja (From-Email), uporabljen pri pošiljanju e-pošte. Poskrbite, da je SPF nastavljen tako, da mail.fastcomments.com sme pošiljati e-pošto v imenu domene, uporabljene v tem atributu. **/
    emailFromEmail?: string
    /** READONLY. Kdaj je bil objekt ustvarjen. **/
    createdAt: string
    /** Logotip, povezan s to domeno. Uporablja se v e-pošti. Uporabite HTTPS. **/
    logoSrc?: string
    /** Manjši logotip, povezan s to domeno. Uporabite HTTPS. **/
    logoSrc100px?: string
    /** URL za odjavo, uporabljen v nogi vsake poslane e-pošte. Mora biti https, na eni od vaših konfiguriranih domen ali poddomeni ene izmed njih. Podpira spremenljivko "[userId]". Uporabniki SSO so nanj povezani neposredno. Druge uporabnike najprej odjavi FastComments, nato pa so preusmerjeni nanj. Glejte "Za prilagoditev e-pošte" spodaj. **/
    footerUnsubscribeURL?: string
    /** Glave, uporabljene v vsaki poslani e-pošti. Uporabne npr. za nastavitev glav, povezanih z odjavo, za izboljšanje dostave. Vnos List-Unsubscribe podpira spremenljivko "[userId]" in se uporablja samo za uporabnike SSO. **/
    emailHeaders?: Record<string, string>
    /** Onemogoči vse povezave za odjavo. Ni priporočeno, lahko škoduje stopnjam dostave. **/
    disableUnsubscribeLinks?: boolean
    /** Konfiguracija DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura DKIM konfiguracije'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Ime domene v vašem DKIM zapisu. **/
    domainName: string
    /** Izbirnik DKIM ključa (key selector), ki ga želite uporabiti. **/
    keySelector: string
    /** Javni ključ v PEM formatu. Vrnjen v GET odgovorih. **/
    publicKey: string
    /** @deprecated Ni več vrnjen v API odgovorih. Sprejet pri zapisu zaradi združljivosti nazaj. **/
    privateKey?: string
}
[inline-code-end]

### Za avtentikacijo

Konfiguracija domen se uporablja za določanje, katere strani lahko gostijo FastComments widget za vaš račun. To je osnovna oblika
avtentikacije, kar pomeni, da lahko dodajanje ali odstranjevanje konfiguracij domen vpliva na razpoložljivost vaše FastComments namestitve
v produkciji.

Ne odstranjujte ali posodabljajte lastnosti `domain` konfiguracije `Domain Config` za domeno, ki je trenutno v uporabi, razen če je nameravana onemogočitev te domene.

To ima enako vedenje kot odstranjevanje domene iz [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Upoštevajte tudi, da bo odstranjevanje domene iz vmesnika `My Domains` odstranilo vsako ustrezno konfiguracijo za to domeno, ki je bila morda dodana prek tega vmesnika.

### Za prilagoditev e-pošte

Povezavo za odjavo v nogi e-pošte ter funkcijo odjave z enim klikom, ki jo ponujajo številni e-poštni odjemalci, je mogoče konfigurirati prek tega API-ja z definicijo `footerUnsubscribeURL` oziroma `emailHeaders`.

`footerUnsubscribeURL` je mogoče nastaviti tudi brez API-ja, na strani [My Domains](https://fastcomments.com/auth/my-account/configure-domains) pod **Show Advanced Options**, v razdelku **Unsubscribe Page** za vsako domeno.

`footerUnsubscribeURL` mora biti URL `https://`, katerega gostitelj je ena od vaših konfiguriranih domen ali poddomena ene izmed njih. Na primer, če je konfigurirana `example.com`, sta dovoljena tako `https://example.com/unsubscribed` kot `https://www.example.com/unsubscribed`. Drugi URL-ji so zavrnjeni s kodo napake `footer-unsubscribe-url-invalid`.

Vedenje `footerUnsubscribeURL` je odvisno od uporabnika, ki prejema e-pošto:

- **Uporabniki SSO** so povezani neposredno na vaš URL, pri čemer je `[userId]` zamenjan z njihovim SSO uporabniškim ID-jem. Vaša stran je odgovorna za njihovo odjavo, npr. z nastavitvijo `optedInNotifications` na `false` pri `SSOUser` prek API-ja.
- **Vsi ostali uporabniki**, kot so gostujoči komentatorji, so najprej povezani na FastComments, ker lahko samo FastComments preveri njihovo zahtevo. FastComments jih odjavi od vseh e-poštnih obvestil o komentarjih in jih nato preusmeri na vaš URL, da lahko potrditev prikažete na svoji strani. Prijava ni potrebna. Če je povezava potekla, FastComments namesto preusmeritve prikaže svojo stran z napako.

Odjava z enim klikom iz e-poštnih odjemalcev deluje za vsakega uporabnika. Uporabniki, ki niso uporabniki SSO, vedno prejmejo glavi FastComments `List-Unsubscribe` in `List-Unsubscribe-Post`, tudi če `emailHeaders` definira lastni, saj vaša končna točka nima načina za preverjanje njihovih zahtev. E-poštni odjemalci pošiljajo zahteve z enim klikom v ozadju, zato teh ni nikoli preusmerjeno.

### Za DKIM

Ko definirate svoje DKIM DNS zapise, preprosto posodobite DomainConfig z vašo DKIM konfiguracijo, uporabljajoč definirano strukturo.