### Installation depuis GitHub

Installez directement depuis un tag de version (recommandé, entièrement reproductible) :

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Épinglez le tag plutôt qu'une branche afin que les builds soient déterministes. La même forme fonctionne dans `requirements.txt` :

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Chaque [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) taguée dispose également d'une wheel compilée en pièce jointe si vous préférez installer directement un artefact binaire.

### Contenu de la bibliothèque

Cette bibliothèque contient deux modules : le client API généré et la bibliothèque Python principale qui contient des utilitaires écrits à la main pour faciliter l'utilisation de l'API, y compris la prise en charge du SSO.

- [Documentation de la bibliothèque cliente API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Documentation de la bibliothèque principale, y compris des exemples SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### APIs publiques vs sécurisées

Pour le client API, il existe trois classes : `DefaultApi`, `PublicApi` et `ModerationApi`. La classe `DefaultApi` contient les méthodes qui nécessitent votre clé API, et la classe `PublicApi` contient les méthodes qui peuvent être appelées directement depuis un navigateur/appareil mobile/etc. sans authentification. La classe `ModerationApi` fournit une suite étendue d'APIs de modération en direct et rapides. Chaque méthode de `ModerationApi` accepte un paramètre `sso` et peut s'authentifier via SSO ou un cookie de session FastComments.com.