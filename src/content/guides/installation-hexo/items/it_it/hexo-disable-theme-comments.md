Molti temi Hexo includono impostazioni per sistemi di commenti di terze parti. Se il tuo tema visualizza già una sezione commenti, disabilitala nella configurazione del tema in modo che gli articoli non mostrino due sezioni commenti.

Il tema predefinito, `landscape`, visualizza una sezione commenti negli articoli quando `disqus_shortname` è impostato, oppure quando `valine.enable` è `true` e `appId` e `appKey` di Valine sono impostati. Per disabilitarli, rimuovi il valore di `disqus_shortname` e imposta `valine.enable` su `false` nella configurazione del tema (`_config.landscape.yml` nella radice del sito, oppure il `_config.yml` del tema stesso).

Per altri temi, consulta la documentazione del tema per il nome delle sue impostazioni dei commenti.