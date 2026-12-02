WP Engine privzeto predpomni strani 600 sekund (10 minut) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments pripomoček se izriše v brskalniku obiskovalca: predpomnjena HTML vsebuje element `<div id="fastcomments-widget">` in skript, ki se nalaga iz `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU račune). Za obiskovalce, ki niso prijavljeni v WordPress, konfiguracija pripomočka na strani identificira samo objavo, zato lahko ista predpomnjena stran streže vsem njim. Novi komentarji se pojavijo brez čiščenja predpomnilnika.

#### Čiščenje predpomnilnika po aktivaciji

Strani, predpomnjene pred aktivacijo vtičnika, še vedno vsebujejo prejšnji oddelek za komentarje teme, dokler njihov vnos v predpomnilniku ne poteče. Da jih takoj posodobite, enkrat počistite predpomnilnik po zaključku nastavitve FastComments, z eno od metod iz [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress admin: kliknite zavihek `WP Engine` v glavnem meniju, izberite `Caching` in kliknite `Clear All Caches`.
- User Portal: na strani `Sites` kliknite ime okolja, v levem meniju (pod `Manage`) izberite `Cache` in izberite `Clear all caches`.

`Clear All Caches` izprazne tudi Edge Full Page Cache, ko je ta omogočen.

#### Prijavljeni uporabniki in SSO

Ko je SSO možnost vtičnika omogočena, vsaka stran vključuje SSO payload za prijavljenega uporabnika WordPress. Privzete izključitve predpomnilnika WP Engine vključujejo vsako zahtevo s piškotkom, katerega ime vsebuje `wordpress_` in ima nastavljeno vrednost, kar zajema piškotek `wordpress_logged_in_`, WP Engine pa navaja, da [seje prijavljenih uporabnikov obidejo predpomnilnik strani](https://wpengine.com/support/cookies-and-php-sessions/). Stran, ki vsebuje SSO payload enega uporabnika, zato ni strežena drugemu obiskovalcu.

Ista izključitev velja za zahteve REST API vtičnika s strani za nastavitve, ki se pošiljajo s prijavnim piškotkom administratorja.

#### Edge Full Page Cache in CDN

Edge Full Page Cache (EFPC) predpomni HTML strani v omrežju WP Engine za domene na Global Edge Security ali Advanced Network. Dokumentacija WP Engine navaja, da EFPC ne upošteva izključitev po meri za piškotke, in da strani, ki ustvarjajo personalizirano vsebino v PHP, kot so strani iz vtičnikov za članstvo in LMS, morda ne delujejo pravilno z njim. Če je EFPC omogočen za domeno in je FastComments SSO vklopljen, preverite, da strani prijavljenih uporabnikov niso v skupni rabi: prijavite se v WordPress in odprite objavo, nato odprite isto objavo v zasebnem oknu brskalnika. Pripomoček v zasebnem oknu vas ne sme prikazati kot prijavljenega.

CDN WP Engine streže statična sredstva spletnega mesta. Skript FastComments in zahteve API pripomočka gredo na strežnike FastComments, ne na domeno spletnega mesta, zato jih CDN WP Engine ne predpomni.