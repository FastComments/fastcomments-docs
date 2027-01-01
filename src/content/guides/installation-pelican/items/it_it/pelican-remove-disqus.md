Il tema `notmyidea` mostra una sezione commenti Disqus negli articoli quando sia `DISQUS_SITENAME` che `SITEURL` sono impostati. Poiché `SITEURL` è di solito vuoto durante lo sviluppo, la sezione Disqus potrebbe essere assente nell'anteprima locale e presente nel sito pubblicato.

Per mostrare solo FastComments, rimuovi la riga `DISQUS_SITENAME` sia da `pelicanconf.py` che da `publishconf.py`, poi genera nuovamente il sito. Questo rimuove anche lo script di conteggio commenti Disqus del tema e i link ai commenti negli elenchi degli articoli.

Il tema `simple` non include una sezione commenti.

Altri temi possono avere le proprie impostazioni per i commenti. Consulta la documentazione del tema per i loro nomi e disabilitali in modo che gli articoli non mostrino due sezioni di commenti.