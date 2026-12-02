Mange Hexo-temaer inkluderer indstillinger for tredjeparts-kommentarsystemer. Hvis dit tema allerede viser en kommentarsektion, så deaktivér den i temakonfigurationen, så indlæg ikke viser to kommentarsektioner.

Standardtemaet, `landscape`, viser en kommentarsektion på indlæg, når `disqus_shortname` er sat, eller når `valine.enable` er `true` og Valines `appId` og `appKey` er sat. For at deaktivere disse, fjern `disqus_shortname`-værdien og sæt `valine.enable` til `false` i temakonfigurationen (`_config.landscape.yml` i sidens rodmappe, eller temaets egen `_config.yml`).

For andre temaer, henvises til temaets dokumentation for navnet på dets kommentarindstillinger.