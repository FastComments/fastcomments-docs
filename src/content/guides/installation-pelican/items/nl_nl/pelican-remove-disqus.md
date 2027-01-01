Het `notmyidea`-thema toont een Disqus-commentaarsectie op artikelen wanneer zowel `DISQUS_SITENAME` als `SITEURL` zijn ingesteld. Omdat `SITEURL` tijdens de ontwikkeling meestal leeg is, kan de Disqus-sectie afwezig zijn in de lokale preview en aanwezig op de gepubliceerde site.

Om alleen FastComments te tonen, verwijdert u de regel `DISQUS_SITENAME` uit zowel `pelicanconf.py` als `publishconf.py`, en genereert u de site opnieuw. Dit verwijdert ook het Disqus-commentaartellerscript van het thema en de commentaarlinks in artikeloverzichten.

Het `simple`-thema bevat geen commentaarsectie.

Andere thema's kunnen hun eigen commentaarinstellingen hebben. Raadpleeg de documentatie van het thema voor hun namen en schakel ze uit, zodat artikelen niet twee commentaarsecties tonen.