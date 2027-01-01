Denne guide dækker installation af FastComments WordPress-plugin på et websted hostet på WordPress VIP: tilføjelse af pluginet til applikationens GitHub-repository, aktivering af det og tilknytning af webstedet til FastComments. De sidste afsnit dækker de dele af WordPress VIP-platformen, der påvirker pluginet: ikke-produktionsmiljøer og datasynkronisering, page cache og Cron Control.

Kommentarer på et WordPress VIP-websted håndteres af WordPress-kommentarsystemet eller af et installeret kommentarplugin. FastComments-pluginet erstatter temaets kommentarfelt med FastComments-widgeten. Moderering, notifikationer og SSO fungerer på samme måde som på ethvert WordPress-websted og er dokumenteret i [WordPress-guiden](/guide-installation-wordpress.html).

WordPress VIP vedligeholder ikke en liste over forhåndsgodkendte tredjepartsplugins. Deres dokumentation beskriver, hvordan man evaluerer et plugin, før det tilføjes til en applikation ([Third-party plugins](https://docs.wpvip.com/plugins/third-party-plugins/)).

Denne guide kræver en FastComments-konto. [Du kan oprette en konto her.](https://fastcomments.com/auth/tenant-signup?packageId=flex)