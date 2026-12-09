De FastComments widget wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg elk domein toe waarop de site wordt geopend, inclusief productie-, staging- en preview-hostnames.

#### Preview-URL's

Een app zonder primair domein wordt in preview-modus geserveerd op een `*.pressdns.com` subdomein, en alle caching is uitgeschakeld op preview-URL's ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Om FastComments te testen op een preview-URL, voeg je die hostname toe op de domeinconfiguratiepagina.

#### Staging-sites

Een Pagely staging-site is een aparte app met zijn eigen primaire domein, meestal een subdomein zoals `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Voeg het staging-domein toe op de domeinconfiguratiepagina.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopieert zowel de bestanden als de database, dus een staging-site die van productie is gekloond behoudt de FastComments plugin-instellingen en de token die de plugin verbindt met je FastComments account. De staging-site laadt dezelfde commentaarthreads als productie, omdat de plugin elke thread identificeert via de WordPress post-ID.

Sinds versie 3.20.0 detecteert de plugin dat de site draait op een ander adres dan waarop deze was verbonden. Het stopt met het synchroniseren van comments en gebruikers op die site en toont een melding in de WordPress admin met drie keuzes:

- `This is a copy`: synchronisatie blijft uit en comments zijn alleen-lezen op deze site. Gebruik dit voor een staging-site.
- `The site moved`: de verbinding verhuist naar dit adres en de synchronisatie wordt hier hervat. De site op het oude adres stopt met synchroniseren.
- `This is a new site`: de site wordt losgekoppeld van FastComments en de installatie begint opnieuw. Comments in WordPress worden bewaard.

Totdat een beheerder kiest, kunnen bezoekers van de staging-site nog steeds comments plaatsen, en die comments verschijnen op de productiesite. De uitzondering is een site waar WordPress een omgevingstype anders dan `production` rapporteert. Comments zijn daar alleen-lezen voordat er een keuze is gemaakt. Kies `This is a copy` na elke kloon naar een nieuw staging-adres.

Om een site gepauzeerd te houden ongeacht het adres, voeg je `define('FASTCOMMENTS_SAFE_MODE', true);` toe aan de `wp-config.php`. Synchronisatie blijft uit en comments zijn alleen-lezen totdat deze regel wordt verwijderd.

#### Domeinaliassen

Als de site reageert op extra domeinen die zijn toegevoegd in Atomic onder het `Domains` tabblad van de app ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), zoals `www.example.com`, voeg dan ook elke alias toe op de domeinconfiguratiepagina.