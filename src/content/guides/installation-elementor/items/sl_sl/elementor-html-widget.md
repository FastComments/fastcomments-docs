HTML pripomoček (widget) v Elementorju sprejema HTML, CSS in JavaScript ter je vključen v brezplačni vtičnik Elementor ([HTML widget](https://elementor.com/help/html-widget/)). Uporabite ga lahko za dodajanje komentarjev na posamezno stran, na primer prvo stran (landing page), brez vtičnika FastComments.

Privzeto lahko HTML pripomoček uporabljajo samo skrbniki. To je mogoče spremeniti v Elementorjevem upravitelju vlog (Role Manager).

1. Odprite stran v urejevalniku Elementor.
2. Povlecite pripomoček `HTML` s plošče pripomočkov na mesto, kjer naj se prikažejo komentarji.
3. Prilepite naslednjo kodo v polje `HTML Code`:

[code-example-start config = {}; title = 'Koda FastComments za Elementor'; code-example-end]

Objavite stran, ali pa jo posodobite, če je že objavljena.

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika (tenant ID). Če je ID najemnika v izseku `demo`, se prijavite in ponovno naložite to stran, ali pa zamenjajte `demo` z [vašim ID-jem najemnika](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentarjev

Izsek identificira nit komentarjev na podlagi URL-ja strani, zato lahko isto kodo prilepite na več strani in vsaka stran ima svojo nit. Če želite nit ohraniti, ko se URL spremeni, v konfiguraciji nastavite [URL ID](/guide-customizations-and-configuration.html#url-id), z drugačno vrednostjo na vsaki strani.

#### Uporabite eno metodo na stran

HTML pripomoček ne odstrani razdelka za komentarje WordPress. Če stran prikazuje tudi razdelek za komentarje WordPress, izklopite `Allow Comments` v nastavitvah strani.

Izseka ne dodajajte na prispevke, ki prikazujejo komentarje prek vtičnika FastComments. Vtičnik identificira niti po ID-ju prispevka WordPress, izsek pa po URL-ju strani, zato bi prikazali različni niti. Načrtovana sinhronizacija vtičnika ne kopira komentarjev, objavljenih prek izseka, v podatkovno bazo WordPress.