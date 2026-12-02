Veel Hexo-thema's bevatten instellingen voor externe commentaarsystemen. Als jouw thema al een commentaarsectie weergeeft, schakel deze dan uit in de themaconfiguratie zodat berichten niet twee commentaarsecties tonen.

Het standaardthema, `landscape`, geeft een commentaarsectie weer op berichten wanneer `disqus_shortname` is ingesteld, of wanneer `valine.enable` `true` is en de Valine `appId` en `appKey` zijn ingesteld. Om deze uit te schakelen, verwijder de waarde van `disqus_shortname` en zet `valine.enable` op `false` in de themaconfiguratie (`_config.landscape.yml` in de hoofdmap van de site, of de eigen `_config.yml` van het thema).

Voor andere thema's raadpleeg je de documentatie van het thema voor de naam van de commentaarinstellingen.