L'éditeur de snippet s'ouvre. Au-dessus de la zone de contenu, sélectionnez `Code View`, puis collez le code suivant dans la zone de contenu :

[inline-code-attrs-start title = 'Snippet intelligent FastComments pour DropInBlog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Lorsque vous êtes connecté à FastComments, le snippet contient votre ID de tenant à la place de `demo`. S'il affiche toujours `tenantId: 'demo'`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

Sous `Snippet Name` à droite, saisissez un nom tel que `FastComments`. Ce nom n'est affiché que dans DropInBlog. Laissez `Active` activé.

<div class="screenshot white-bg">
    <div class="title">Code FastComments dans l'éditeur de snippet</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Le code FastComments collé dans le Code View de l'éditeur de snippet intelligent DropInBlog" />
</div>

Lorsque le snippet est enregistré, l'éditeur reformate le code et ajoute un `<br>` à l'intérieur du `<div>`. Cela n'affecte pas la section des commentaires.