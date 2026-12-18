Chaque fois qu'un instructeur ajoute FastComments via l'éditeur LMS ou le sélecteur de contenu (un placement LTI Deep Linking), FastComments demande quel style de commentaires utiliser. Ce sont les trois mêmes styles que nos plugins Moodle, Open LMS, Chamilo et Open edX.

<div class="screenshot white-bg">
    <div class="title">Le sélecteur de style de commentaires</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Le sélecteur de style de commentaires FastComments avec les options Comments, Collab Chat et Collab Chat + Comments" />
</div>

#### Comments

Une discussion en fil de discussion. Les utilisateurs publient des commentaires, répondent, votent et utilisent les mentions. **Comments** est sélectionné par défaut et ajoute le même fil de commentaires que les versions précédentes de l'intégration.

Les lancements qui ne passent pas par le sélecteur, comme une activité FastComments ajoutée depuis le sélecteur d'activités de Moodle, utilisent toujours ce style.

#### Collab Chat

Pour l'annotation sociale d'une lecture. L'instructeur donne un titre à la lecture et colle son texte. Les titres, listes, liens, tableaux et la mise en forme sont conservés, et les images sont conservées lorsqu'elles se chargent en `https`.

Les étudiants ouvrent la lecture dans le LMS, surlignent n'importe quel passage et discutent de ce passage dans un chat qui s'ouvre juste à côté. Tous les membres du cours voient les passages surlignés et peuvent rejoindre chaque discussion. Les étudiants sont connectés via le lancement LTI, comme pour les commentaires.

#### Collab Chat + Comments

La même lecture avec des discussions en ligne, plus une section de commentaires en fil de discussion en dessous pour discuter de la lecture dans son ensemble.

#### Remarques sur les lectures

- **Chaque placement a ses propres discussions.** Une lecture copiée dans un autre cours, ou dans le cours du trimestre suivant, commence avec des discussions vierges à cet endroit. Le texte de la lecture est partagé.
- **Ajoutez une nouvelle lecture pour les modifications.** Les surlignages sont ancrés au texte exact de la lecture. Une fois que les étudiants ont commencé à en discuter, ajoutez une nouvelle lecture pour une version révisée.
- **Le contenu collé est nettoyé.** Les scripts, les styles, les cadres intégrés et tout ce qui n'est pas de la mise en forme de document simple sont supprimés lors de l'enregistrement de la lecture. Les lectures peuvent atteindre environ 500 Ko de texte après nettoyage.
- **Les images se chargent depuis leur hôte d'origine.** Une image collée dans une lecture est chargée depuis l'endroit où elle est hébergée, sans envoyer l'adresse de la page du LMS, mais cet hôte voit l'adresse IP de l'étudiant.