Chaque fois qu'un enseignant ajoute FastComments à une Page, un Quiz, une Annonce ou un Module, FastComments demande quel style de commentaires utiliser. Il s'agit des trois mêmes styles que nos plugins Moodle, Open LMS, Chamilo et Open edX.

<div class="screenshot white-bg">
    <div class="title">Choisir un style de commentaires dans Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Le sélecteur de style de commentaires FastComments dans la boîte de dialogue Canvas Link Resource from External Tool" />
</div>

#### Comments

Une discussion en fil de discussion. Les utilisateurs publient des commentaires, répondent, votent et utilisent les mentions. **Comments** est sélectionné par défaut et ajoute le même fil de commentaires que les versions précédentes de l'intégration, de sorte que les enseignants qui ne veulent que des commentaires cliquent sur **Add** et ont terminé.

Les commentaires sous les devoirs (l'emplacement **Assignment View**) utilisent toujours ce style. Rien n'y est demandé.

#### Collab Chat

Pour l'annotation sociale d'une lecture. L'enseignant donne un titre à la lecture et colle son texte (à partir d'un document, d'une page web ou d'ailleurs). Les titres, listes, liens, tableaux et la mise en forme sont conservés. Les images sont conservées lorsqu'elles se chargent en `https`.

Les étudiants ouvrent la lecture dans Canvas, surlignent n'importe quel passage et discutent de ce passage dans un chat qui s'ouvre juste à côté. Tous les membres du cours voient les passages surlignés et peuvent rejoindre chaque discussion. Une barre au-dessus de la lecture indique le nombre de discussions et qui est en ligne.

<div class="screenshot white-bg">
    <div class="title">Une lecture Collab Chat dans un module Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Une lecture dans Canvas avec un passage surligné et la barre Collab Chat montrant une discussion" />
</div>

#### Collab Chat + Comments

La même lecture avec des discussions en ligne, plus une section de commentaires en fil de discussion en dessous pour discuter de la lecture dans son ensemble.

#### Notes sur les lectures

- **Chaque emplacement a ses propres discussions.** Une lecture ajoutée à deux cours, ou copiée dans le cours du trimestre suivant, commence avec des discussions vierges dans chacun d'eux. Le texte de la lecture est partagé.
- **Ajoutez une nouvelle lecture pour les modifications.** Les surlignages sont ancrés au texte exact de la lecture. Une fois que les étudiants ont commencé à en discuter, ajoutez une nouvelle lecture pour une version révisée plutôt que d'attendre que les anciennes discussions soient déplacées.
- **Le contenu collé est nettoyé.** Les scripts, les styles, les cadres intégrés et tout ce qui n'est pas de la mise en forme de document simple sont supprimés lors de l'enregistrement de la lecture. Les lectures peuvent atteindre environ 500 Ko de texte après nettoyage.
- **Les images se chargent depuis leur hôte d'origine.** Une image collée dans une lecture est chargée depuis l'endroit où elle est hébergée, sans envoyer l'adresse de la page Canvas, mais cet hôte voit l'adresse IP de l'étudiant. Utilisez des images provenant d'hôtes de confiance pour votre institution.