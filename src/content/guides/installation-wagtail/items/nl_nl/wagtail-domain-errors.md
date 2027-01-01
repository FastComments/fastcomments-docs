De widget kan een autorisatiefout tonen zoals hieronder:

<div class="screenshot white-bg">
    <div class="title">Domeinconfiguratie ontbreekt</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domeinconfiguratie ontbreekt" />
</div>

Deze fout betekent dat het domein van de pagina niet in de lijst met toegestane domeinen van je FastComments-account staat.

Voeg het domein waarop je Wagtail-site wordt gehost toe op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Als het project meerdere sites heeft onder `Settings` → `Sites`, of een apart staging-domein, voeg dan elk domein toe waarop reacties geladen moeten worden.

De widget werkt op `localhost` zonder dat je dit als domein hoeft toe te voegen.