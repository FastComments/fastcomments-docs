Les AI Agents sont disponibles sur les offres **Flex**, **Pro** et **Unlimited**, ainsi que sur les offres **Plus** et **Business** pour les comptes qui les possèdent. Les offres Creators et Mini ne les incluent pas.

### Limites au niveau de l'offre

Chaque niveau d'offre définit :

- **Des plafonds de budget quotidiens et mensuels par défaut.** Vous pouvez les réduire par agent ; augmenter le plafond du compte nécessite une offre avec un plafond supérieur. Voir [Vue d'ensemble des budgets](#budgets-overview).

Les chiffres exacts sont affichés sur la [page de tarification](https://fastcomments.com/traffic-pricing) et sur la page de facturation de votre compte. Ils sont également affichés directement dans le formulaire d'édition de l'agent, afin que vous n'ayez jamais à quitter le formulaire pour trouver votre plafond.

FastComments Pro et FastComments Business incluent 200 $/mois d'utilisation d'IA, et FastComments Plus en inclut 50 $/mois. FastComments Unlimited n'a aucun plafond sur l'utilisation de l'IA ni sur le nombre d'agents. Flex est facturé au tarif de 20 $ par million de tokens. Les agents utilisent le dernier modèle z.ai GLM ou DeepSeek, selon votre choix, au même tarif.

### La facturation doit être valide

Les AI Agents ne s'exécutent que si le tenant dispose d'une **facturation valide enregistrée**. Si le moyen de paiement devient invalide, tous les agents sont mis en pause et la page AI Agents affiche une bannière demandant à la personne ayant le rôle **Billing Admin** de mettre à jour la facturation. Les agents reprennent automatiquement une fois la facturation rétablie - aucune reprise ni rattrapage des déclencheurs déclenchés pendant la panne.

Il s'agit d'un prérequis strict : la consommation de tokens est facturée sur votre compte, la plateforme n'enverra donc aucun appel LLM sans moyen de paiement fonctionnel.

### Qui peut gérer les agents

Les pages d'administration des agents sont protégées par le rôle de tableau de bord **Customization Admin**. Les **Comment Moderator Admins** peuvent examiner et décider des approbations (voir [Workflow d'approbation](#approval-workflow)) mais ne peuvent pas créer ni modifier d'agents. Les **Billing Admins** reçoivent les [e-mails d'alerte de budget](#budget-alerts), qu'ils aient ou non accès aux agents.