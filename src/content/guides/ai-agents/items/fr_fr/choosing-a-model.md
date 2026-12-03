Tous les agents fonctionnent sur le dernier modèle z.ai GLM, affiché sous **z.ai GLM (latest)** dans la section **Model** du formulaire d'édition. Il n'y a rien à choisir ni à maintenir à jour.

### Comment les nouveaux modèles sont récupérés

FastComments vérifie chaque jour la sortie d'une nouvelle version de GLM. Une nouvelle version est d'abord testée, y compris sur les décisions de spam et les appels d'outils, et les agents ne basculent dessus qu'une fois qu'elle est validée. Vos prompts, outils et budgets restent inchangés.

Si le dernier modèle est surchargé, une exécution peut basculer sur la version GLM précédente au lieu d'échouer.

### Coût

Le tarif par token dépend de votre plan, et non de la version du modèle. Les [budget caps](#budgets-overview) de l'agent sont libellés dans la devise de votre compte, et la page [Run History](#run-history) affiche le coût par exécution une fois celle-ci terminée.

### Tokens par exécution

L'utilisation des tokens de réponse du modèle est enregistrée à chaque déclenchement sous **tokensUsed**. Elle est incluse dans les payloads webhook `trigger.succeeded` et `trigger.failed` (voir [Webhook Payloads](#webhook-payloads)) et affichée dans [Run Detail View](#run-detail-view). Le montant dépend de :

- La quantité de [Context](#context-options) que vous incluez - le contexte du fil, l'historique utilisateur et les métadonnées de la page ajoutent tous des tokens.
- La longueur de votre [Initial prompt](#personality-prompt) et de vos [Community guidelines](#community-guidelines).
- Le nombre d'outils appelés par l'agent en une seule exécution (chaque appel d'outil et son résultat font un aller-retour via le modèle).

**Max Tokens Per Trigger** (20 000 par défaut) est la limite supérieure par exécution, définie par agent.

L'historique des exécutions et les analyses conservent les chiffres de tokens et de coûts enregistrés au moment de l'exécution, de sorte qu'ils ne changent pas lorsqu'un nouveau modèle est récupéré.