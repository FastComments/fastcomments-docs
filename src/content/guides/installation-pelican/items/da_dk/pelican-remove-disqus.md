Temaet `notmyidea` viser en Disqus-kommentarsektion på artikler, når både `DISQUS_SITENAME` og `SITEURL` er angivet. Da `SITEURL` normalt er tomt under udvikling, kan Disqus-sektionen mangle i den lokale forhåndsvisning, men være til stede på det publicerede websted.

For kun at vise FastComments skal du fjerne linjen `DISQUS_SITENAME` fra både `pelicanconf.py` og `publishconf.py` og derefter generere webstedet igen. Dette fjerner også temaets Disqus-kommentartæller-script og kommentarlinkene på artikeloversigterne.

Temaet `simple` indeholder ikke en kommentarsektion.

Andre temaer kan have deres egne kommentarindstillinger. Se temaets dokumentation for deres navne, og deaktivér dem, så artiklerne ikke viser to kommentarsektioner.