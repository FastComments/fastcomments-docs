Un outil LTI 1.3 qui n'est pas déjà dans la bibliothèque d'App itslearning doit être enregistré par itslearning. La documentation développeur d'itslearning décrit deux chemins :

- Enregistrement dans la bibliothèque d'App. itslearning ajoute un outil à sa bibliothèque d'App globale lorsqu'un client commun en fait la demande. La demande passe par votre bureau itslearning local.
- Enregistrement limité au site. La possibilité d'enregistrer votre propre application pour votre propre site uniquement peut être activée par votre support itslearning local.

Contactez votre interlocuteur du support itslearning, demandez l'un de ces chemins pour FastComments, et fournissez les valeurs ci-dessous.

#### Configuration de l'outil FastComments

itslearning demande ces valeurs au fournisseur de l'outil :

| Champ itslearning | Valeur FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Niveau de confidentialité

Le niveau de confidentialité d'itslearning pour un outil est par défaut Anonymous. Demandez un niveau de confidentialité qui envoie le nom et l'email de l'utilisateur. FastComments utilise le nom comme nom d'affichage du commentateur et l'email pour les notifications. Lorsqu'aucun nom n'est envoyé, les commentateurs sont affichés comme « LMS User ».

#### Deployment ID

itslearning peut générer un Deployment ID pour chaque site client ou utiliser un Deployment ID global pour l'outil. Demandez un Deployment ID pour votre site.

#### Valeurs renvoyées par itslearning

Après l'enregistrement, itslearning fournit :

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Conservez-les pour l'étape suivante.