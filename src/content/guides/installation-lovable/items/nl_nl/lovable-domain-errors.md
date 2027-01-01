De widget kan een autorisatiefout tonen zoals hieronder:

<div class="screenshot white-bg">
    <div class="title">Domeinconfiguratie ontbreekt</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domeinconfiguratie ontbreekt" />
</div>

Deze fout betekent dat het domein van de pagina niet in de lijst met toegestane domeinen van je FastComments-account staat.

Voeg elk domein waarop reacties geladen moeten worden toe op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account:

- Het gepubliceerde adres, dat de vorm `your-app.lovable.app` heeft. Workspaces op de Business- en Enterprise-plans kunnen adressen van de vorm `app-name.workspace-subdomain.lovable.app` gebruiken.
- Je aangepaste domein, als de app er een heeft. Lovable biedt aangepaste domeinen aan op betaalde plans. Wanneer een aangepast domein als primaire domein is ingesteld, verwijzen het `lovable.app`-adres en de andere domeinen van de app ernaartoe.
- De preview, als de widget daar ook geladen moet worden. De preview heeft een eigen adres. Open de preview in een nieuw tabblad en kopieer de hostnaam uit de adresbalk van de browser.

Voeg de volledige hostnaam toe, inclusief het deel vóór `lovable.app`. Voeg niet alleen `lovable.app` toe, omdat de apps van andere Lovable-gebruikers op hetzelfde domein worden gepubliceerd.

Als je het URL-subdomein wijzigt in de projectinstellingen van Lovable, verplaatst de gepubliceerde app naar een nieuw `lovable.app`-adres. Voeg het nieuwe adres toe aan je FastComments-account.