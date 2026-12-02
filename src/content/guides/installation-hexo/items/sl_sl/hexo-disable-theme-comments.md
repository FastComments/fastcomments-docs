Mnoge teme za Hexo vključujejo nastavitve za komentarje tretjih oseb. Če vaša tema že prikazuje razdelek za komentarje, ga onemogočite v konfiguraciji teme, da objave ne bodo prikazovale dveh razdelkov za komentarje.

Privzeta tema, `landscape`, prikaže razdelek za komentarje na objavah, ko je nastavljen `disqus_shortname`, ali ko je `valine.enable` nastavljen na `true` in sta nastavljena Valine `appId` in `appKey`. Da te onemogočite, odstranite vrednost `disqus_shortname` in nastavite `valine.enable` na `false` v konfiguraciji teme (`_config.landscape.yml` v korenu spletnega mesta ali lastna `_config.yml` teme).

Za druge teme si v dokumentaciji teme oglejte ime njenih nastavitev za komentarje.