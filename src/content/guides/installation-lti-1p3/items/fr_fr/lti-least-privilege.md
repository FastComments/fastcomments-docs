L'intégration LTI 1.3 de FastComments suit le principe du moindre privilège : elle utilise uniquement les claims de lancement nécessaires pour identifier l'utilisateur, rattacher les commentaires au bon cours et à la bonne ressource, et appliquer des permissions basées sur les rôles.

Le reste de cette page répertorie chaque claim consommé par l'intégration, chaque service LTI Advantage qu'elle ne demande pas, et chaque catégorie de données qu'elle ne collecte pas. Les réviseurs sécurité et achats peuvent reprendre les réponses directement depuis les tableaux ci-dessous.

## Éléments de Données Reçus du LMS

Chaque lancement LTI 1.3 transporte un JWT signé provenant du LMS. FastComments extrait les claims suivants de ce JWT et n'utilise rien d'autre :

| Champ | Claim LTI | Objectif | Requis | Stocké |
|-------|-----------|---------|----------|--------|
| Identifiant utilisateur | `sub` | Identifie l'utilisateur de manière cohérente entre les lancements afin que la même personne corresponde au même utilisateur SSO FastComments | Oui | Oui, dans le cadre d'un identifiant SSO interne stable |
| Nom d'affichage | `name` | Attribution affichée à côté des commentaires de l'utilisateur | Oui (repli sur « LMS User » si absent) | Oui |
| Email | `email` | Correspondance de compte, notifications, modération, correspondance avec le support | Optionnel (l'intégration fonctionne sans) | Oui lorsqu'il est fourni |
| URL de l'avatar | `picture` | Affiché sur les commentaires de l'utilisateur | Optionnel | URL uniquement ; FastComments ne télécharge ni ne réhéberge l'image |
| Rôles | `https://purl.imsglobal.org/spec/lti/claim/roles` | Détermine si l'utilisateur est administrateur, instructeur (modérateur) ou apprenant | Oui | Indicateurs `isAdmin` / `isModerator` dérivés sur la session SSO |
| Contexte de cours | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Associe le fil de commentaires au bon cours du LMS | Oui | Oui, dans le cadre de l'identifiant de page résolu |
| Lien de ressource | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Associe les commentaires à la bonne activité ou au bon emplacement d'outil dans le cours | Oui lorsqu'il est présent | Oui, dans le cadre de l'identifiant de page résolu |
| ID de déploiement | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Achemine le lancement vers la bonne configuration de tenant FastComments | Oui | Oui, sur l'enregistrement de configuration LTI FastComments |

## Claims et Scopes Déclarés à l'Enregistrement

Lors de l'enregistrement dynamique LTI 1.3, FastComments s'enregistre avec `scope: ""` (aucun scope OAuth supplémentaire) et déclare uniquement ces claims OpenID Connect :

`iss`, `sub`, `name`, `email`, `picture`

Il enregistre deux types de messages :

- `LtiResourceLinkRequest` - le lancement de cours standard vers FastComments.
- `LtiDeepLinkingRequest` - permet aux instructeurs de placer l'outil FastComments dans un cours.

Aucun jeton d'accès supplémentaire n'est demandé au LMS.

## Services LTI Advantage Non Demandés

| Service / scope | Demandé ? | Raison |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Non | L'intégration n'a pas besoin de la liste des participants d'un cours ; l'identité de l'utilisateur arrive avec chaque lancement |
| Assignment and Grade Services (AGS) - scopes lineitem, score, result | Non | L'intégration ne prend pas en charge le carnet de notes |
| Deep Linking au-delà du retour de placement standard | Aucune donnée supplémentaire | Le deep linking n'est utilisé que pour le placement de l'outil par les instructeurs ; aucun contenu de cours n'est énuméré. Pour les styles Collab Chat, FastComments stocke le titre et le texte que l'instructeur colle dans son propre sélecteur, et non rien lu depuis le LMS |

## Données Non Collectées

Au-delà de LTI lui-même, FastComments ne demande ni ne reçoit les éléments suivants du LMS ou de l'utilisateur :

| Catégorie | Collecté ? |
|----------|------------|
| Notes des étudiants | Non |
| Soumissions de devoirs | Non |
| Registres de présence | Non |
| Listes complètes des participants | Non |
| Identifiants gouvernementaux | Non |
| Date de naissance | Non |
| Adresse postale ou numéro de téléphone | Non |
| Informations financières | Non |
| Identifiants d'administrateur du LMS | Non |

## Périmètres d'Accès

- FastComments ne reçoit des données que dans le cadre d'un lancement LTI 1.3 autorisé, signé par les clés enregistrées du LMS. L'intégration ne rappelle pas le LMS pour obtenir des informations supplémentaires.
- Les jetons de lancement sont à usage unique et à durée de vie courte. Les jetons rejoués ou expirés sont rejetés.
- Les administrateurs du LMS contrôlent l'endroit où l'outil est déployé dans leur plateforme. D2L Brightspace, par exemple, prend en charge le scoping par org-unit par déploiement et des paramètres de sécurité par déploiement, ce qui permet aux administrateurs de restreindre l'outil à des cours ou org units spécifiques plutôt que de le rendre disponible globalement. Moodle, Blackboard, Sakai et Schoology offrent des contrôles par déploiement équivalents dans leurs implémentations LTI 1.3.

## Stockage et Conservation

FastComments conserve les données dérivées de LTI pendant la durée du service de commentaires actif et conformément aux paramètres de conservation configurés par le client. Les données de commentaires sont stockées dans un stockage de production chiffré au repos. En cas de résiliation du compte ou de demande de suppression écrite, FastComments supprime ou anonymise les données du client conformément à l'accord applicable.

Pour plus de détails sur le stockage et le traitement des données, consultez la <a href="https://fastcomments.com/privacy-policy" target="_blank">Politique de confidentialité de FastComments</a>.

## Cadence de Révision

Toute nouvelle fonctionnalité LTI nécessitant des claims, scopes ou services LTI Advantage supplémentaires est examinée avant sa publication afin de confirmer que l'accès demandé est nécessaire et proportionné à la fonctionnalité livrée.

## Déclaration Courte pour les Questionnaires de Sécurité

> FastComments applique le moindre privilège et la minimisation des données à son intégration LTI 1.3. L'intégration utilise uniquement les claims de lancement LTI nécessaires pour authentifier l'utilisateur (`sub`, `name`, `email`, `picture`), déterminer son rôle, et identifier le cours et la ressource auxquels les commentaires appartiennent. FastComments ne demande pas les Names and Role Provisioning Services, les Assignment and Grade Services, les données du carnet de notes, la présence, les listes complètes de participants, ni l'accès administratif au LMS. Les administrateurs du LMS conservent le contrôle des org units, cours et déploiements dans lesquels l'outil est disponible.