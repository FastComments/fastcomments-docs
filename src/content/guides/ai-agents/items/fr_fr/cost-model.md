Le coût des agents est basé sur les **tokens**. Chaque appel LLM renvoie un nombre de tokens, la plateforme convertit ce nombre en cents USD en utilisant le tarif par token du modèle, et ces cents sont facturés sur les budgets de l'agent et du tenant.

### Ce qui est facturé

- **Tous les appels LLM**, y compris l'appel qui ne produit aucune action d'outil (« l'agent a décidé de ne rien faire »). L'inférence est payée même lorsqu'aucune action n'en résulte.
- **Les appels en dry-run**. Le dry-run signifie « ne pas agir, mais appeler quand même le LLM » - l'appel LLM coûte pareil. Voir [Mode Dry-Run](#dry-run-mode).
- **Les appels de replay**. Les replays sont des exécutions en dry-run sur des commentaires historiques. Ils coûtent des tokens. Voir [Exécutions de test (Replays)](#test-runs-replays).

### Ce qui n'est pas facturé

- **Les déclencheurs qui ne produisent jamais d'appel LLM.** Les cas abandonnés avant le LLM (dépassement de budget, limitation de débit, incompatibilité de périmètre, facturation invalide, prévention de boucles) coûtent zéro token. Voir [Raisons d'abandon](#drop-reasons).
- **Le dispatch des outils.** Appeler `pin_comment` ou tout autre outil ne coûte pas de tokens en soi - seul l'aller-retour LLM en coûte.
- **`search_memory`.** Il est en lecture seule et ne produit pas son propre aller-retour LLM.

### Coût par exécution

Une seule exécution d'agent peut appeler le LLM plusieurs fois - le résultat de chaque appel d'outil est renvoyé au modèle afin qu'il puisse soit appeler un autre outil, soit terminer. Ainsi, `tokensUsed` sur une exécution est la somme de tous les aller-retours LLM de cette exécution.

Les principaux contributeurs au coût en tokens par exécution :

- **Les longs [prompts initiaux](#personality-prompt) et [règles communautaires](#community-guidelines)** - ils sont inclus à chaque exécution.
- **Les [options de contexte](#context-options)** - contexte du fil, historique utilisateur, métadonnées de la page. Chacun ajoute des tokens.
- **Le texte du commentaire lui-même** - les commentaires longs coûtent plus cher.
- **Plusieurs appels d'outils en une exécution** - le message de résultat de chaque outil est renvoyé au modèle.
- **Les lectures de mémoire** - `search_memory` renvoie jusqu'à 25 enregistrements (plafonnés à 8000 caractères de contenu au total). La plupart de ces octets vont dans le prompt suivant.

**Max Tokens Per Trigger** (20 000 par défaut) plafonne la taille de la **réponse** par appel LLM. Il ne plafonne pas la taille de l'entrée.

### Conversion tokens en cents

La plateforme applique un tarif unique par package de tenant (`flexLLMCostCents` pour `flexLLMUnit` tokens). Le coût par token est au niveau du package, il ne change donc pas lorsque les agents passent à un [modèle plus récent](#choosing-a-model). La [Vue détaillée d'exécution](#run-detail-view) affiche le coût par exécution dans votre devise une fois l'exécution terminée.

### Où le coût est enregistré

Chaque exécution enregistre son nombre brut de tokens et son coût par exécution. Les totaux quotidiens et mensuels sont agrégés dans la [page Analytics](#analytics-page).

### Comment lire le coût

- **Coût par exécution** : [Vue détaillée d'exécution](#run-detail-view) -> champ `Cost`.
- **Agrégat quotidien / mensuel** : [page Analytics](#analytics-page) -> graphiques d'utilisation du budget et de coût quotidien.
- **Coût par action** : également sur la Vue détaillée d'exécution, utile pour ajuster lorsqu'une boucle d'outils d'un agent est anormalement longue.

### Voir aussi

- [Choisir un modèle](#choosing-a-model) - sur quel modèle les agents s'exécutent.
- [Options de contexte](#context-options) - d'où vient le coût supplémentaire.
- [Vue d'ensemble des budgets](#budgets-overview) - les plafonds stricts qui empêchent les coûts incontrôlés.