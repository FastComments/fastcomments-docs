Kinsta predpomni celotne strani na ravni strežnika in, ko je omogočeno Edge Caching, tudi v Cloudflarejevem omrežju. FastComments deluje z obema predpomnilnikoma brez izjem ali pravil za predpomnilnik.

#### Anonimni obiskovalci

Vtičnik izpiše element `<div id="fastcomments-widget">` in skripto, ki se naloži iz `cdn.fastcomments.com` in pokliče `FastCommentsUI`. Komentarji se naložijo v brskalniku obiskovalca in niso vgrajeni v HTML. Za obiskovalce, ki niso prijavljeni v WordPress, konfiguracija pripomočka na strani identificira samo objavo, zato lahko ista predpomnjena stran streže vsem njim. Novi komentarji se prikažejo brez čiščenja predpomnilnika.

#### Prijavljeni uporabniki in SSO

Ko je SSO omogočen v vtičniku, HTML strani vsebuje SSO-paket prijavljenega uporabnika WordPress. Kinsta ne streže predpomnjenih strani prijavljenim uporabnikom:

- Strežniški predpomnilnik Kinsta zazna piškotke prijave WordPress in za te zahteve obide predpomnilnik ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching obide predpomnilnik, kadar koli je uporabnik prijavljen ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

SSO-paket uporabnika se zato nikoli ne shrani v predpomnjeno stran in ni posredovan drugemu obiskovalcu. Nastavitev SSO je opisana v [vodniku za WordPress](/guide-installation-wordpress.html).

#### Čiščenje predpomnilnika

Počistite predpomnilnik po namestitvi, konfiguraciji ali odstranitvi vtičnika, da predpomnjene strani upoštevajo spremembo. Predpomnjene strani privzeto potečejo po 24 urah.

- V MyKinsta pojdite na `Sites > sitename > Caching > Server Caching` in kliknite `Clear cache`. Če je omogočen Edge Caching, počistite tudi tega pod `Caching > Edge Caching`, kar počisti samo predpomnilnik na robu.
- V nadzorni plošči WordPress kliknite `Clear Caches` v upravni orodni vrstici ali uporabite stran `Kinsta Cache` v levi navigaciji. Oboje zagotavlja Kinsta MU vtičnik, ki ga Kinsta namesti na svoja mesta.
- Z WP-CLI prek SSH zaženite `wp kinsta cache purge --all`.

Prilagoditve pripomočka, narejene v nadzorni plošči FastComments, ne zahtevajo čiščenja predpomnilnika, ker jih pripomoček naloži v brskalniku.