Parfois, FastComments doit envoyer des e-mails à vos utilisateurs, notamment si vous n'utilisez pas Secure SSO.

Cela inclut par exemple la vérification de leur compte ou de leur activité lors du premier commentaire. FastComments
leur enverra également des notifications pour les réponses à leurs commentaires.

Lorsque FastComments envoie des e-mails à vos utilisateurs, nous utilisons un nom d'expéditeur et une adresse e-mail par défaut : `FastComments Robot` et `noreply@fastcomments.com`.

Nous utilisons également notre propre logo dans le pied de page de ces e-mails.

Si vous disposez de FastComments Flex, Pro ou Unlimited, tout cela peut être personnalisé par domaine via la « page Mes domaines » :

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formulaire de paramètres e-mail par domaine avec les champs Nom d\'expéditeur, E-mail d\'expéditeur et téléchargement du logo'; title='Personnalisation du nom d\'expéditeur, de l\'e-mail et du logo' app-screenshot-end]

Lors de la personnalisation du logo affiché dans les e-mails, assurez-vous que la taille que vous téléchargez correspond à la taille que vous souhaitez afficher dans le pied de page de l'e-mail.

### Lors de la personnalisation du `From Domain`

Si vous personnalisez le `From Domain`, les fournisseurs et clients de messagerie doivent savoir que FastComments est autorisé à envoyer des e-mails en votre nom. Sinon,
définir le `From Domain` sans suivre les étapes ci-dessous entraînera probablement l'arrivée des e-mails dans les spams.

#### 1. Configurer SPF

Pour permettre à FastComments d'envoyer des e-mails de manière sécurisée en tant que votre domaine, assurez-vous d'ajouter un enregistrement SPF qui nous le permet.

Assurez-vous qu'il existe des enregistrements SPF autorisant `mail.fastcomments.com` et `sib.fastcomments.com` à envoyer du courrier en tant que votre domaine.

Vous trouverez plus d'informations à ce sujet ici : https://mailtrap.io/blog/multiple-spf-records/

#### 2. Configurer DKIM

En plus de SPF, vous devriez configurer DKIM. Une fois votre configuration DNS prête, vous pouvez cliquer sur « Show Advanced » dans la page de configuration des domaines
pour afficher les paramètres DKIM par domaine.

Vous pouvez également [invoquer l'API](/guide-api.html#domain-config-structure) pour définir la configuration DKIM.

### Liens de désabonnement

Lors de l'utilisation de SSO, les fonctionnalités de désabonnement utilisées dans les e-mails et notifications peuvent être personnalisées [via l'API DomainConfigs](/guide-api.html#domain-config-structure).

### Obfuscation des liens dans les e-mails

Si la réputation du domaine de votre site entraîne l'arrivée des e-mails de notification dans les spams, vous pouvez faire passer les boutons « voir le commentaire » par `fastcomments.com` au lieu de créer un lien direct vers votre page. Les fournisseurs de messagerie évaluent chaque lien dans le corps de l'e-mail en fonction de la réputation de la destination, donc lorsque votre domaine est signalé, les liens directs contribuent au score de spam, quelle que soit la propreté de votre configuration d'envoi.

Activez cette option sous « Show Advanced » sur la page Mes domaines, dans la section « Email Link Obfuscation ». Le paramètre est défini par domaine.

Lorsque cette option est activée, les liens dans les e-mails de mention, de réponse, de nouveau commentaire, de page abonnée, de commentaire de profil et de résumé sont réécrits en jetons courts qui redirigent vers la page d'origine au clic. La destination est liée à votre tenant : la redirection ne transmet que vers des URL dont l'hôte correspond à l'un de vos domaines configurés, et les jetons expirent automatiquement après 30 jours.

L'expérience après le clic reste inchangée. Les lecteurs arrivent toujours sur votre page avec le commentaire visible à l'écran.