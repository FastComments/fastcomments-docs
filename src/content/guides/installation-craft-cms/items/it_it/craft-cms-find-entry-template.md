Le sezioni di tipo Channel e Structure assegnano gli URL alle loro voci tramite l'impostazione `Entry URI Format`. Quando Craft abbina una richiesta a una voce, renderizza il `Template` designato della sezione e fornisce a quel template una variabile `entry`.

1. Nel pannello di controllo, vai su `Settings` → `Sections`.
2. Fai clic sulla sezione le cui voci devono avere i commenti, ad esempio un canale blog.
3. Prendi nota del percorso nell'impostazione `Template` della sezione. Il file del template si trova nella cartella `templates/` del progetto.

Aggiungere il widget a questo template limita i commenti alle voci di quella sezione. Per aggiungere commenti alle voci di più sezioni, ripeti il passaggio successivo nel template di ciascuna sezione, oppure aggiungi il widget a un layout condiviso come descritto in [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).