Pantheonov Global CDN predpomni celotne strani. FastComments deluje z njim brez pravil predpomnilnika ali izključitev, tako na WordPressu kot na Drupalu.

#### Anonimni obiskovalci

Vtičnik za WordPress in modul za Drupal izpisujeta vsebnik in skript, ki se naloži iz `cdn.fastcomments.com` in pokliče `FastCommentsUI`. Komentarji se naložijo v brskalniku obiskovalca in niso izrisani v HTML. Konfiguracija pripomočka na strani je enaka za vse anonimne obiskovalce strani, zato so predpomnjene strani pravilne za vse anonimne obiskovalce, novi komentarji pa se prikažejo brez čiščenja predpomnilnika.

Modul za Drupal svojemu izpisu doda tudi kontekst predpomnilnika `user` in oznako predpomnilnika `config:fastcomments.settings`, tako da Drupalov lastni predpomnilnik izrisa razlikuje pripomoček po uporabniku in ga prekliče, ko se nastavitve modula shranijo.

#### Prijavljeni uporabniki in SSO

Ko je SSO omogočen, HTML strani vsebuje SSO-paket prijavljenega uporabnika. Global CDN ne predpomni zahtevkov, ki nosijo piškotek seje. Pantheonov seznam vzorcev piškotkov, ki razveljavijo predpomnilnik, vključuje ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, ki se ujema z Drupalovimi piškotki sej `SESS` in `SSESS`.
- `wordpress[A-Za-z0-9_]*`, ki se ujema z WordPressovim piškotkom `wordpress_logged_in_`.

Zahtevki prijavljenih uporabnikov obidejo predpomnilnik, zato SSO-paket nikoli ni shranjen v predpomnjeno stran ali posredovan drugemu obiskovalcu. Seznam piškotkov določi Pantheon za celotno platformo in ga ni mogoče spremeniti za posamezno spletno stran.

#### Čiščenje predpomnilnika

Počistite predpomnilnik okolja po omogočanju, nastavljanju ali odstranjevanju FastComments na njem:

- V Site Dashboard odprite okolje in kliknite `Clear Caches`. To počisti predpomnilnike okolja in Global CDN.
- Z Terminusom:

[inline-code-attrs-start title = 'Počisti predpomnilnik Live okolja'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Pri namestitvi na Live iz nadzorne plošče možnost `Clear Caches` počisti predpomnilnik kot del namestitve. Prilagoditve pripomočka, narejene v nadzorni plošči FastComments, ne zahtevajo čiščenja predpomnilnika, ker jih pripomoček naloži v brskalniku.