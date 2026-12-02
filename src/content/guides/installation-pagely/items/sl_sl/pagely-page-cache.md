PressCACHE je Pagelyjev predpomnilnik strani, ki temelji na NGINX. Pripomoček FastComments se izriše v brskalniku obiskovalca: predpomnjena HTML vsebina vsebuje element `<div id="fastcomments-widget">` in skript, ki se nalaga iz `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU račune). Za obiskovalce, ki niso prijavljeni v WordPress, konfiguracija pripomočka na strani identificira samo objavo, zato lahko ista predpomnjena stran streže vsem njim. Novi komentarji se prikažejo brez izpraznitve predpomnilnika.

#### Izpraznitev predpomnilnika po aktivaciji

Strani, predpomnjene pred aktivacijo vtičnika, še vedno vsebujejo prejšnjo sekcijo komentarjev teme. PressCACHE [samodejno izprazni relevantne strani](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work), ko je objava spremenjena ali objavljena, vendar aktivacija vtičnika ne spremeni nobene objave. Po končani nastavitvi FastComments enkrat izpraznite vse predpomnjene strani, z uporabo ene od metod v Pagelyjevih [navodilih za izpraznitev](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress admin: kliknite `Pagely`, nato `App Dashboard`, in pritisnite `Purge All Caches + CDN`.
- Atomic nadzorna plošča: kliknite `Apps` v levem meniju, izberite aplikacijo, kliknite ikono CDN pod imenom aplikacije, in kliknite `Purge Cache`. Datum `Last Purged` se posodobi na trenutni čas.
- WP-CLI prek SSH, iz domačega imenika spletnega mesta ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Izprazni Pagelyjev predpomnilnik strani in CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Prijavljeni uporabniki in SSO

Ko je omogočena SSO možnost vtičnika, vsaka stran vključuje SSO payload za prijavljenega WordPress uporabnika. PressCACHE ne streže predpomnjenih strani obiskovalcem, ki so prijavljeni v WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), zato stran, ki vsebuje SSO payload enega uporabnika, ni strežena drugemu obiskovalcu.

Pagely lahko nastavi [ključe po meri za predpomnilnik](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), vključno s ključem, ki streže predpomnjene strani prijavljenim uporabnikom. Ne uporabljajte pravila, ki predpomni strani za prijavljene uporabnike, medtem ko je omogočen FastComments SSO.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) dostavlja statične vire spletnega mesta, kot so CSS, JavaScript, slike in pisave. Skript FastComments in API zahteve pripomočka gredo na strežnike FastComments, ne na domeno spletnega mesta, zato jih PressCDN ne predpomni.