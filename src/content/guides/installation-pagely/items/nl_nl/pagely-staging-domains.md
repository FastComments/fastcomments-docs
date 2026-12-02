De FastComments-widget wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg elk domein toe waarop de site wordt geopend, inclusief productie-, staging- en preview-hostnames.

#### Preview-URL's

Een app zonder primair domein wordt in preview-modus geserveerd op een `*.pressdns.com` subdomein, en alle caching is uitgeschakeld op preview-URL's ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Om FastComments te testen op een preview-URL, voeg je die hostname toe op de domeinconfiguratiepagina.

#### Staging-sites

Een Pagely staging-site is een aparte app met zijn eigen primaire domein, meestal een subdomein zoals `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Voeg het staging-domein toe op de domeinconfiguratiepagina.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopieert zowel de bestanden als de database, dus een staging-site die van productie is gekloond behoudt de instellingen van de FastComments-plugin. De staging-site gebruikt dan hetzelfde FastComments-account en laadt dezelfde commentaarthreads als productie, omdat de plugin elke thread identificeert via de WordPress post ID. Reacties die op staging worden geplaatst, verschijnen op de productiesite. Verwijder testreacties na het testen vanaf de FastComments-moderatiepagina.

De gekopieerde database bevat ook de token die de plugin verbindt met FastComments, dus de staging-site voert zijn eigen commentaarsynchronisatie uit met hetzelfde account. Deactiveer de plugin op staging wanneer deze niet wordt getest. Door deactivering wordt de token verwijderd uit de staging-database en stopt de synchronisatie daar. Dit verandert niets aan de productiesite.

#### Domeinaliassen

Als de site reageert op extra domeinen die in Atomic zijn toegevoegd onder het tabblad `Domains` van de app ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), zoals `www.example.com`, voeg dan ook elke alias toe op de domeinconfiguratiepagina.