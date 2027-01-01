Avec Secure SSO, les visiteurs connectés à votre site Django commentent avec leur compte du site. Le [package FastComments Django](/guide-lib-django.html) crée les données SSO signées sur le serveur et affiche le widget via une balise de template.

Le package prend en charge Django 4.2, 5.0, 5.1 et 5.2, et nécessite Python 3.10 ou supérieur. Wagtail 8.1 prend en charge Django 5.2, 6.0 et 6.1, donc avec Wagtail 8.1, le package s'applique aux projets utilisant Django 5.2. Sur les autres versions de Django, générez les données SSO dans votre propre code serveur comme décrit dans la [documentation Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Utiliser le package dans le template des commentaires

Installez le package et ajoutez `fastcomments_django` à `INSTALLED_APPS` comme décrit dans la [documentation du package](/guide-lib-django.html). Ajoutez ensuite la configuration à votre fichier de settings :

[inline-code-attrs-start title = 'Paramètres FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` est votre [secret API FastComments](https://fastcomments.com/auth/my-account/api-secret). Ne l'affichez pas dans un template ni en JavaScript.

Remplacez le contenu de `includes/fastcomments.html` par la balise de template :

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Les liens de connexion et de déconnexion du widget utilisent les motifs d'URL Django nommés `login` et `logout`. Si votre projet utilise d'autres URLs, définissez `LOGIN_URL` et `LOGOUT_URL` dans les paramètres `SSO`.

La balise lit l'utilisateur connecté à partir de la requête. Les comptes de l'administration Wagtail sont des utilisateurs Django, donc un éditeur connecté à l'administration commente également avec ce compte sur le site public.

Par défaut, le package utilise la clé primaire de l'utilisateur Django comme identifiant utilisateur FastComments. La documentation du package décrit comment mapper l'ID, le nom et l'avatar à d'autres champs. Choisissez l'ID avant le lancement, car le changer plus tard sépare les utilisateurs de leurs commentaires existants.

La sortie de ce template contient des données pour l'utilisateur connecté. Ne la placez pas dans un fragment de template mis en cache et ne la servez pas depuis un cache de page partagé entre les utilisateurs.