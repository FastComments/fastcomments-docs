Le package installe quatre types de modules. Joomla ne les place sur aucune page tant que vous ne le faites pas.

| Module | Description |
|---|---|
| **FastComments - Widget** | Commentaires, chat en direct, chat collaboratif ou chat d'images sur n'importe quelle page. |
| **FastComments - Recent Comments** | Les derniers commentaires sur l'ensemble de votre site. |
| **FastComments - Recent Discussions** | Les pages avec l'activité de discussion la plus récente. |
| **FastComments - Top Pages** | Vos pages les plus commentées. |

## Ajouter un module

1. Allez dans `Content > Site Modules` et cliquez sur `New`.
2. Choisissez l'un des modules `FastComments - ...`.
3. Choisissez une position de template, comme une barre latérale.
4. Utilisez **Menu Assignment** et **Access** pour choisir les pages où il s'affiche et qui peut le voir.
5. Enregistrez.

Les modules utilisent le Tenant ID, la région et les paramètres SSO du plugin. Recent Comments, Recent Discussions et Top Pages peuvent définir leur propre Tenant ID, et Recent Comments et Recent Discussions définissent le nombre d'éléments à afficher (1 à 50). L'onglet Advanced contient les options Layout, Module Class et Caching des modules principaux.

<div class="screenshot white-bg">
    <div class="title">Recent Comments dans une barre latérale</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments dans une barre latérale" />
</div>

## Module Widget

<div class="screenshot white-bg">
    <div class="title">Module Widget configuré comme chat en direct sur tout le site</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Module Widget configuré comme chat en direct sur tout le site" />
</div>

| Paramètre | Description |
|---|---|
| **Widget** | Commentaires, Chat en direct, Chat collaboratif, Chat collaboratif + Commentaires, ou Chat d'images. |
| **Thread Identifier** | Vide donne à chaque page son propre fil de discussion : une page d'article utilise le fil de l'article, les autres pages utilisent leur URL. Une valeur fait que toutes les pages où le module s'affiche partagent ce fil, comme `site-chat` pour un chat en direct sur tout le site. |
| **Content Selector** | Pour le Chat collaboratif et le Chat d'images, un sélecteur CSS pour l'élément auquel se rattacher. |

Le module Widget place FastComments sur les pages que le plugin ne couvre pas, comme les pages de contact, les pages de catégories et les composants tiers. Sur une page d'article, il peut ajouter un widget différent au fil de l'article, comme un chat en direct à côté des commentaires du plugin. Il ne répète pas un widget que la page affiche déjà pour le même fil, donc un module Comments sur un article où le plugin affiche des commentaires ne rend rien.