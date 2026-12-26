Par défaut, FastComments est livré avec une détection de spam entraînable.

Au fur et à mesure que vous modérez les commentaires et les marquez comme **Spam**, ou que vous marquez comme **Not Spam** des commentaires automatiquement détectés comme **Spam**, le système de détection de spam apprend de ces actions pour déterminer plus précisément ce que vous considérez comme du spam.

Les commentaires marqués comme **Spam** ne seront pas automatiquement approuvés, ils ne s'afficheront donc pas tant qu'ils n'auront pas été explicitement marqués comme **Not Spam**.

La détection de spam peut être désactivée via la page des paramètres de modération des commentaires.

### Différents détecteurs de spam

FastComments prend en charge trois méthodes de détection de spam :

1. Un classificateur Naïve-Bayes traditionnel entraîné en continu, partagé entre tous les tenants de FastComments.com.
2. Un classificateur Naïve-Bayes traditionnel entraîné en continu, **isolé** pour votre tenant.
3. L'utilisation d'un LLM (grand modèle de langage).

Tout le monde a accès aux classificateurs Naïve-Bayes partagés et isolés.

L'option LLM est sélectionnable dans la page des paramètres de modération des commentaires si vous êtes sur Flex, qui facture en fonction des tokens utilisés, ou sur Unlimited, qui l'inclut.

### Facteur de confiance

FastComments ajuste le filtre de spam pour un utilisateur en fonction du niveau de confiance qui lui est accordé sur le site concerné.

Par exemple, si les administrateurs ont épinglé plusieurs de ses commentaires, il s'agit probablement d'un utilisateur très fiable. Ou, s'il est membre du site depuis longtemps et a publié de nombreux commentaires, son facteur de confiance peut également être élevé.

### SSO

Les commentaires publiés par des utilisateurs SSO peuvent être considérés comme du spam et seront vérifiés comme tels. L'exception concerne le cas où l'utilisateur SSO a la même adresse e-mail qu'un utilisateur du tenant disposant d'une ou plusieurs des permissions suivantes :

- Account Owner
- Super Admin
- Comment Moderator Admin

Les utilisateurs SSO disposant de ces permissions ne verront pas leurs commentaires vérifiés pour le spam.

### Messages répétés

FastComments détecte et empêche les messages répétés. Il détecte également les messages répétés très similaires afin de contribuer à prévenir le spam. Cette fonctionnalité ne peut pas être désactivée car elle empêche notre plateforme d'être utilisée à des fins abusives. Si un utilisateur a un facteur de confiance élevé, cela est pris en compte lors de la prévention des messages répétés.