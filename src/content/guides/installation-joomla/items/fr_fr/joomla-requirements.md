- Joomla 4.4 ou version ultérieure, y compris Joomla 5 et 6
- PHP 7.4 ou version ultérieure sur Joomla 4.4, et PHP 8.1 ou version ultérieure sur Joomla 5 et 6, comme l'exige Joomla lui-même
- Un compte [FastComments](https://fastcomments.com). Le SSO sécurisé, la synchronisation des pages et les e-mails des auteurs nécessitent également votre API Secret.

Pour Joomla 3.9 et 3.10, utilisez plutôt le [paquet Joomla 3](#joomla-3-and-k2).

L'extension ne dépend que du noyau Joomla. Les scripts sont chargés via le Web Asset Manager de Joomla sans scripts inline, de sorte que le widget fonctionne sous une Content Security Policy stricte.

Un repli `<noscript>` affiche les commentaires rendus côté serveur aux visiteurs et aux crawlers sans JavaScript.