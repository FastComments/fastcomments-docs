Cette page explique comment ajouter FastComments à un cours Brightspace après qu'un administrateur a enregistré l'outil et créé un déploiement. Si l'outil n'est pas encore enregistré, consultez d'abord le guide d'enregistrement D2L.

<div class="screenshot white-bg">
    <div class="title">FastComments intégré comme sujet d'unité dans Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments exécuté dans une unité Brightspace, montrant des commentaires en fil de discussion et un sélecteur de mentions @" />
</div>

Brightspace propose deux expériences de création de contenu : **Classic Content** et la **New Content Experience** (également appelée **Lessons**). Les deux exposent FastComments, mais les chemins de menu diffèrent. Chaque section ci-dessous couvre les deux lorsqu'ils divergent.

#### Localiser l'outil FastComments

L'outil FastComments apparaît à deux endroits dans un éditeur de contenu de cours :

1. Le sélecteur d'activités, accessible depuis le bouton **Add Existing** d'un module/unité (intitulé **Add Existing Activities** dans les anciennes versions de Brightspace). FastComments apparaît directement dans le sélecteur dans les versions actuelles de Brightspace ; les versions plus anciennes le placent dans un sous-menu **External Learning Tools**. Dans les deux cas, FastComments est ajouté comme sujet autonome.
2. La boîte de dialogue **Insert Stuff** dans l'éditeur HTML, sous **LTI Advantage**. Cela intègre FastComments en ligne dans un sujet HTML via le flux de deep linking LTI.

Si FastComments n'apparaît dans aucun des deux sélecteurs, le déploiement n'est pas activé pour l'unité organisationnelle qui héberge le cours. Demandez à votre administrateur Brightspace d'ouvrir **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > outil FastComments > **View Deployments**, d'ouvrir le déploiement et d'ajouter l'unité organisationnelle du cours (ou une unité organisationnelle parente) sous **Org Units**.

#### Ajouter FastComments comme sujet dans un module

Classic Content :

1. Ouvrez le cours et cliquez sur **Content** dans la barre de navigation.
2. Sélectionnez le module qui doit contenir la discussion (ou créez-en un via **Add a module**).
3. Cliquez sur **Add Existing** (Brightspace ancien : **Add Existing Activities** > **External Learning Tools**).
4. Dans le sélecteur, cliquez sur **FastComments**. Brightspace crée un sujet dans le module et vous ramène à la vue du contenu.
5. Cliquez sur le nouveau sujet. Renommez-le avec un intitulé descriptif comme `FastComments Discussion` à l'aide de l'éditeur de titre en ligne.

New Content Experience (Lessons) :

1. Ouvrez le cours et cliquez sur **Content**.
2. Ouvrez l'unité et la leçon qui doivent contenir la discussion.
3. Cliquez sur **Add** > **Existing Activity** et sélectionnez **FastComments** (Brightspace ancien : imbriqué sous **External Learning Tools**).
4. L'activité est ajoutée à la leçon.
5. Cliquez sur le titre de l'activité pour le renommer.

La première fois qu'un utilisateur (instructeur ou étudiant) ouvre le sujet, FastComments initialise le fil de discussion pour ce lien de ressource. Le fil est lié à l'ID du lien de ressource, donc renommer ou déplacer le sujet ne change pas le fil chargé.

#### Intégrer FastComments en ligne dans un sujet HTML

Utilisez ce flux lorsque vous souhaitez que les commentaires apparaissent sous une lecture, une vidéo ou un autre contenu dans la même page de sujet plutôt que comme un sujet séparé.

1. Ouvrez ou créez un sujet HTML dans le module/la leçon.
2. Cliquez sur **Edit HTML** pour ouvrir l'éditeur HTML de Brightspace.
3. Placez le curseur à l'endroit où le fil de commentaires doit apparaître.
4. Cliquez sur le bouton **Insert Stuff** (icône de pièce de puzzle dans la barre d'outils de l'éditeur).
5. Dans la boîte de dialogue Insert Stuff, faites défiler jusqu'à **LTI Advantage** et cliquez sur **FastComments**.
6. FastComments demande un style de commentaire. Conservez **Comments** pour un fil de commentaires, ou choisissez **Collab Chat** (ou **Collab Chat + Comments**) et collez un texte de lecture que les étudiants pourront surligner et commenter en ligne. Cliquez sur **Add**. Voir [Styles de commentaire](#lti-commenting-styles).
7. Brightspace revient à l'éditeur HTML avec un bloc d'espace réservé représentant le lancement LTI. Cliquez sur **Save and Close** sur le sujet.

Lorsque le sujet se charge, Brightspace remplace l'espace réservé par une iframe qui lance automatiquement FastComments via LTI. Les étudiants voient le fil de discussion en ligne.

Un seul sujet HTML peut contenir plusieurs intégrations FastComments avec deep linking. Chaque intégration obtient son propre fil car chaque lien profond produit un ID de lien de ressource distinct.

#### Sujet de module vs lien rapide en ligne

Choisissez l'approche **sujet de module** lorsque :

- La discussion est l'activité principale de cette étape dans le module.
- Vous souhaitez que le sujet apparaisse dans la table des matières de Brightspace, le suivi d'achèvement et Class Progress.

Choisissez l'approche **intégration en ligne** lorsque :

- Les commentaires doivent se situer sous un autre contenu sur la même page.
- Vous ne voulez pas d'élément séparé traçable pour l'achèvement dans la table des matières.

#### Visibilité, brouillon et conditions de publication

Un nouveau sujet FastComments est visible par les étudiants par défaut. Pour le masquer pendant sa configuration :

1. Dans l'éditeur de contenu, cliquez sur le titre du sujet (Classic) ou sur le menu à trois points de l'activité (New Content Experience).
2. Définissez le statut sur **Draft** (Classic) ou désactivez **Visibility** (New Content Experience).

Les sujets en brouillon sont invisibles pour les étudiants. Les instructeurs et les assistants voient toujours ces sujets avec un badge « Draft ».

Pour restreindre le sujet à un groupe ou une section spécifique :

1. Ouvrez le sujet.
2. Cliquez sur le menu du titre du sujet > **Edit Properties In-place** (Classic) ou **Edit** > **Restrictions** (New Content Experience).
3. Sous **Release Conditions**, cliquez sur **Create**.
4. Choisissez **Group enrollment** ou **Section enrollment**, sélectionnez le groupe/la section et enregistrez.

Les conditions de publication se cumulent avec le mappage de rôles propre à FastComments. Les étudiants qui ne peuvent pas voir le sujet n'obtiennent pas de lancement LTI.

#### Ce que voient les étudiants au premier lancement

Lorsqu'un étudiant clique sur le sujet (ou charge un sujet HTML avec une intégration) :

1. Brightspace effectue le lancement LTI 1.3 en arrière-plan.
2. FastComments reçoit le nom, l'e-mail, l'URL de l'avatar et le rôle LMS de l'étudiant, et le connecte automatiquement. Il n'y a pas d'invite de connexion FastComments.
3. Le fil de commentaires pour ce lien de ressource s'affiche dans l'iframe Brightspace.

Mappage des rôles au lancement :

- Brightspace `Administrator` devient un **admin** FastComments pour le fil (modération complète, suppression, bannissement et accès à la configuration).
- Brightspace `Instructor` devient un **moderator** FastComments (épingler, masquer, supprimer, bannir).
- Tous les autres rôles (`Learner`, `TeachingAssistant`, etc.) deviennent des commentateurs standard.

Les commentaires sont attribués au compte Brightspace de l'étudiant. Si l'étudiant modifie son nom ou son avatar dans Brightspace, le prochain lancement LTI synchronise la modification.

#### Verrouiller l'accès public (recommandé)

Par défaut, les données de commentaires FastComments sont lisibles publiquement. Quiconque peut deviner l'URL d'un fil ou un point d'accès API peut consulter ses commentaires, même en dehors de Brightspace. Pour les discussions de cours, vous voudrez presque certainement restreindre la consultation aux apprenants inscrits uniquement.

Ouvrez votre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">page de personnalisation du widget</a> et créez une règle avec **Require SSO To View Comments** activé, puis définissez le niveau de sécurité sur **Secure SSO** afin que les fils ne puissent être chargés que via le lancement LTI signé.

Voir [Protéger les fils de commentaires avec l'authentification unique](/guide-customizations-and-configuration.html#sso-require-to-view-comments) pour le guide complet, y compris comment limiter la règle à un seul domaine ou à une seule page.

#### Hauteur de l'iframe et redimensionnement

FastComments émet le postMessage `org.imsglobal.lti.frameResize` à chaque rendu de fil et à chaque modification de contenu (nouveau commentaire, développement des réponses). Brightspace écoute ce message et ajuste la hauteur de l'iframe afin que le fil ne soit pas tronqué et n'affiche pas de barre de défilement interne.

Si l'iframe reste à une hauteur fixe trop courte :

- Vérifiez que le cours est chargé en HTTPS. L'écouteur postMessage de Brightspace rejette les frames à contenu mixte.
- Vérifiez qu'aucune extension de navigateur ne bloque le canal postMessage.
- Pour les intégrations en ligne dans un sujet HTML, le HTML environnant ne doit pas envelopper l'iframe dans un conteneur à hauteur fixe. Supprimez tout `style="height: ..."` en ligne de l'élément parent.

#### Pièges spécifiques à Brightspace

**L'outil n'apparaît pas dans le sélecteur Add Existing.** Le déploiement n'est pas activé pour l'unité organisationnelle de ce cours. Un administrateur doit ajouter l'unité organisationnelle (ou une unité parente) à la liste **Org Units** du déploiement. La simple enregistrement de l'outil ne suffit pas ; le déploiement détermine quels cours voient l'outil.

**Incompatibilité de `deployment_id` au lancement.** FastComments épingle le premier `deployment_id` qu'il voit pour un enregistrement (TOFU). Si un administrateur supprime le déploiement d'origine et en crée un nouveau, les lancements depuis le nouveau déploiement sont rejetés avec une erreur d'incompatibilité de déploiement. La solution consiste à réenregistrer FastComments (générez une nouvelle URL d'enregistrement (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">obtenez-la ici</a>) et relancez Dynamic Registration) ; l'ancien enregistrement de configuration est remplacé.

**L'outil se lance mais affiche « Invalid LTI launch ».** Le cours se trouve dans une structure de tenant/org différente de celle couverte par le déploiement, ou le déploiement a été désactivé après l'enregistrement. Revérifiez **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > interrupteur **Enabled** et la liste des unités organisationnelles du déploiement.

**Noms et rôles manquants dans FastComments.** Brightspace inclut dans les lancements LTI les revendications Names and Role Provisioning Services (NRPS). Si un cours a été mis à niveau depuis un ancien lien LTI 1.1, le lancement ne contient pas les revendications `name` et `email`. Rajoutez le sujet FastComments via **Add Existing** (ne migrez pas l'ancien lien) afin que le lancement utilise LTI 1.3.

**L'intégration affiche un écran de connexion au lieu du SSO automatique.** Le sujet HTML a été inséré comme une simple `<iframe>` pointant vers FastComments plutôt que via **Insert Stuff** > **LTI Advantage**. Les iframes simples ignorent le lancement LTI et amènent les utilisateurs sur la page publique de FastComments. Supprimez l'iframe et réinsérez-la via le flux Insert Stuff.