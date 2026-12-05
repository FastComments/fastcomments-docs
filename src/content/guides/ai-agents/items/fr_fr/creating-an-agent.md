Depuis la [page AI Agents](https://fastcomments.com/auth/my-account/ai-agents), vous pouvez créer un agent de deux manières :

- **À partir d'un modèle.** Cliquez sur **Browse templates** et choisissez l'un des quatre agents de démarrage intégrés. Le formulaire arrive pré-rempli et le statut de l'agent est **Dry Run**. Voir [Modèles de démarrage](#starter-templates).
- **À partir de zéro.** Cliquez sur **Create new agent**. Le formulaire arrive vide.

Dans les deux cas, c'est le même formulaire d'édition que vous enregistrez et modifiez ensuite. Cette page parcourt le formulaire de haut en bas.

### Informations de base

- **Nom interne.** Un identifiant court utilisé uniquement dans les tableaux de bord d'administration (historique des exécutions, analyses, journaux d'audit). Les minuscules avec des underscores fonctionnent bien : `moderator`, `welcome_greeter`. Si le nom interne d'un modèle est déjà pris, le formulaire ajoute automatiquement un suffixe (`tos_enforcer_2`, etc.).
- **Nom d'affichage.** Affiché publiquement chaque fois que l'agent publie un commentaire. C'est ce que vos lecteurs voient.
- **Statut.** Disabled, Dry Run ou Enabled. Les nouveaux agents sont toujours en Dry Run par défaut. Voir [États de statut](#status-states).

### Modèle

Les agents s'exécutent par défaut sur le dernier modèle GLM de z.ai, ou sur le dernier modèle DeepSeek si vous choisissez **DeepSeek (latest)**. Voir [Choisir un modèle](#choosing-a-model).

### Budget

Plafonds journaliers et mensuels facultatifs dans la devise de votre compte, plus une liste de vérification **Alert thresholds** (80 % et 100 % par défaut). Voir [Vue d'ensemble des budgets](#budgets-overview) et [Alertes de budget](#budget-alerts).

### Personnalité

Le champ **Initial prompt** est le prompt système qui définit le ton, le rôle et les règles de décision. Texte brut, sans syntaxe de modèle. Voir [Personnalité et prompt initial](#personality-prompt).

### Contexte

Le groupe de champs Contexte comprend trois cases à cocher, une zone de texte de directives et les champs de périmètre :

- Inclure le commentaire parent et les réponses précédentes du même fil de discussion.
- Inclure le facteur de confiance du commentateur, l'âge du compte, l'historique de bannissement et les commentaires récents.
- Inclure le titre de la page, le sous-titre, la description et les balises meta.
- Un bloc de texte facultatif **Community guidelines** qui est ajouté au début de chaque prompt.
- **Restrict to specific pages** - liste blanche de motifs d'URL (un par ligne). Vide signifie à l'échelle du tenant.
- **Restrict to specific locales** - liste blanche de locales via un sélecteur à double liste. Vide signifie toutes les locales.

Plus de contexte produit de meilleures décisions mais augmente le coût en tokens par exécution. Voir [Options de contexte](#context-options), [Directives communautaires](#community-guidelines) et [Périmètre : filtres d'URL et de locale](#scope-url-locale).

### Déclencheurs

Choisissez au moins un événement dans la liste. Pour les déclencheurs à seuil de votes et à seuil de signalements, vous devez également définir le seuil. Le champ facultatif **Delay before running** diffère l'exécution après le déclenchement (utile pour les seuils de signalements où les votes sont encore en cours de stabilisation). Voir [Vue d'ensemble des événements déclencheurs](#triggers-overview) et [Déclencheurs différés](#trigger-deferred-delay).

### Appels d'outils autorisés

Cochez **Allow any tool calls** pour exposer la palette complète d'outils. Sinon, cochez les outils spécifiques que l'agent est autorisé à utiliser - les outils non autorisés sont retirés de la palette du modèle et refusés au moment de l'appel. La sous-section **Ban options** conditionne les variantes destructives de bannissement (delete-all-comments, ban-by-IP) à des activations explicites. Voir [Vue d'ensemble des appels d'outils autorisés](#tools-overview) et [Outil : ban_user](#tool-ban-user).

### Approbations

Cochez les actions qui doivent être approuvées par un humain avant que l'agent ne les exécute. Les approbations ne s'appliquent qu'aux outils que l'agent est autorisé à invoquer ; les outils non autorisés sont refusés d'emblée. Dans la région UE, **ban_user** est verrouillé en position activée par l'article 17 du Digital Services Act. Voir [Flux d'approbation](#approval-workflow) et [Conformité DSA UE article 17](#eu-dsa-compliance).

### Notifications d'approbation

Si les approbations sont activées, choisissez qui reçoit un e-mail :

- **Tous les administrateurs et modérateurs** - propriétaires de compte, super administrateurs et administrateurs modérateurs de commentaires.
- **Utilisateurs spécifiques** - sélectionnés manuellement via un sélecteur à double liste.

La fréquence de livraison individuelle de chaque réviseur (immédiate, résumé horaire, résumé quotidien) est définie sur son propre profil. Voir [Notifications d'approbation](#approval-notifications).

### Statistiques

Lecture seule. Nombre total d'exécutions, horodatage de la dernière exécution et ID du commentaire le plus récent écrit par l'agent (le cas échéant).

### Enregistrement

Cliquez sur **Save agent**. La page redirige vers la liste des agents. Les nouveaux agents sont immédiatement éligibles pour recevoir des déclencheurs en mode dry-run.

### Modification ultérieure

Chaque ligne de la page de liste des agents expose des actions par agent : **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** et **Delete**. Modifier un agent n'affecte pas rétroactivement les exécutions déjà enregistrées - l'historique est préservé. Les instantanés de replay figent également la configuration de l'agent au moment où le replay a été démarré, de sorte que les résultats d'un replay enregistré restent reproductibles même après modification du prompt.