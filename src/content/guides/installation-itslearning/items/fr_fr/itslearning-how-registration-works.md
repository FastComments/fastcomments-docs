itslearning est certifié par 1EdTech en tant que plateforme LTI Advantage Complete. La certification couvre LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, et Assignment and Grade Services 2.0. Consultez la [liste de certification 1EdTech pour itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning ne documente pas LTI Dynamic Registration, l'URL d'enregistrement générée sur la <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">page de configuration LTI 1.3</a> de FastComments n'est donc pas utilisée pour itslearning. La connexion est établie manuellement en échangeant des valeurs de configuration :

1. Vous demandez l'enregistrement auprès du support itslearning et leur communiquez les endpoints FastComments.
2. itslearning renvoie un Client ID, un Deployment ID et ses endpoints de plateforme.
3. Le support FastComments enregistre ces valeurs sur votre compte FastComments.
4. Un administrateur système ajoute l'application FastComments sous **Administration** > **Manage apps**.
5. Les enseignants ajoutent FastComments aux plans de cours.

Chaque élément FastComments d'un cours dispose de son propre fil de commentaires, indexé sur l'ID de lien de ressource LTI.