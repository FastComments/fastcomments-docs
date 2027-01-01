Voer de setup uit op de productieomgeving, omdat de database daar de huidige reacties van de site bevat.

Klik in de WordPress-admin op `FastComments` in het menu. Voor de setup is een gebruiker met de `manage_options`-capability vereist, zoals een beheerder. Er wordt gevraagd of je account in de EU zit, wordt de site verbonden met een FastComments-account en kunnen de bestaande WordPress-reacties van de site worden geüpload. Houd de setup-pagina open totdat de upload is voltooid. Elke setup-stap wordt beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

Als de site nog niet is gelanceerd, stel dan het aangepaste domein in als hoofddomein voordat je de setup uitvoert. De plugin registreert het adres van de site op het moment van verbinden, en een latere adreswijziging pauzeert de synchronisatie totdat een beheerder dit bevestigt. Zie [Environments and Data Sync](#wordpress-vip-environments).

#### Native WordPress-reacties

Nadat de setup is voltooid, wordt de FastComments-widget weergegeven in plaats van het reactiegedeelte van het thema. Verzoeken aan `wp-comments-post.php` en het aanmaken van reacties via de WordPress REST API worden geweigerd met een `403`-respons. Reacties worden gemodereerd in FastComments, en het item `Comments` in het WordPress-adminmenu wordt vervangen door `FastComments`.

Spamplugins die het native WordPress-reactieformulier filteren, zoals Akismet, controleren geen reacties die via FastComments worden geplaatst. FastComments heeft zijn eigen [spamdetectie](/guide-moderation.html#spam-detection).

Een bericht met `Allow comments` uitgeschakeld in WordPress toont de bestaande reacties als alleen-lezen als het thema de reactietemplate voor dat bericht weergeeft.