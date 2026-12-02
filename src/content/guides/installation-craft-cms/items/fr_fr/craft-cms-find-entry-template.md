Les sections de type Channel et Structure fournissent les URL de leurs entrées via le paramètre `Entry URI Format`. Lorsque Craft associe une requête à une entrée, il affiche le `Template` désigné de la section et fournit à ce template une variable `entry`.

1. Dans le panneau de contrôle, allez dans `Settings` → `Sections`.
2. Cliquez sur la section dont les entrées doivent avoir des commentaires, par exemple un canal de blog.
3. Notez le chemin dans le paramètre `Template` de la section. Le fichier du template se trouve dans le dossier `templates/` du projet.

L'ajout du widget à ce template limite les commentaires aux entrées de cette section. Pour ajouter des commentaires aux entrées de plusieurs sections, répétez l'étape suivante dans le template de chaque section, ou ajoutez le widget à un layout partagé comme décrit dans [Ajouter le widget à un layout partagé](#craft-cms-shared-layout).