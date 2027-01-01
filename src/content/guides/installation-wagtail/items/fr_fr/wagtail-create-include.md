Créez un modèle contenant uniquement le code du widget, afin que plusieurs types de pages puissent l'utiliser. Dans un projet créé avec `wagtail start mysite`, les modèles à l'échelle du projet se trouvent dans `mysite/templates/`. Créez `mysite/templates/includes/fastcomments.html` avec le contenu suivant :

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Remplacez `demo` par votre ID de tenant, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si votre compte FastComments se trouve dans la région UE, chargez le script depuis `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet de configuration.

#### Valeurs dans le modèle

- `page.pk` est l'ID de la page. Il est utilisé comme [urlId](/guide-customizations-and-configuration.html#url-id), qui identifie le fil de commentaires. Le fil reste attaché à la page lorsque son slug change.
- `fullpageurl` génère l'URL absolue de la page. FastComments l'utilise dans les e-mails de notification et les liens de modération.
- `page.title` est stocké avec le fil pour être utilisé dans les outils de modération.

Le filtre `stringformat:"s"` affiche l'ID sans formatage numérique. Avec le paramètre `USE_THOUSAND_SEPARATOR` de Django activé, `{{ page.pk }}` peut s'afficher sous la forme `1,234`, ce qui changerait l'identité du fil. Le filtre `escapejs` échappe les guillemets et autres caractères afin qu'un titre ou une URL ne puisse pas casser la chaîne JavaScript.

#### Nom d'hôte du site

Wagtail construit l'URL absolue à partir du `Hostname` et du `Port` de l'enregistrement du site, qui est modifié dans l'administration Wagtail sous `Settings` → `Sites`. Un nouveau projet Wagtail possède un enregistrement de site avec le nom d'hôte `localhost`. Définissez le nom d'hôte sur votre domaine, et définissez le port sur `443` si le site utilise HTTPS. Avec tout autre port, Wagtail génère des URL commençant par `http://`.

Wagtail ne renvoie aucune URL pour une page qui n'appartient à aucun enregistrement de site. Le modèle omet alors `url`.

#### Aperçus

Wagtail définit `request.is_preview` à true lorsqu'un éditeur prévisualise une page, et le modèle ne génère pas le widget dans les aperçus. Une nouvelle page qui n'a pas encore été enregistrée n'a pas d'ID, donc son aperçu n'a aucun fil à charger. Utilisez la page publiée pour vérifier le widget.