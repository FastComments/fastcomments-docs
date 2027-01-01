Führe das Setup in der Produktionsumgebung aus, da deren Datenbank die aktuellen Kommentare der Website enthält.

Klicke im WordPress-Admin auf `FastComments` im Menü. Das Setup erfordert einen Benutzer mit der `manage_options`-Fähigkeit, z. B. einen Administrator. Es fragt, ob sich dein Konto in der EU befindet, verbindet die Website mit einem FastComments-Konto und kann die vorhandenen WordPress-Kommentare der Website hochladen. Lasse die Setup-Seite geöffnet, bis der Upload abgeschlossen ist. Jeder Setup-Schritt ist in der [WordPress-Anleitung](/guide-installation-wordpress.html) beschrieben.

Wenn die Website noch nicht veröffentlicht wurde, lege ihre benutzerdefinierte Domain als primäre Domain fest, bevor du das Setup ausführst. Das Plugin speichert die Adresse der Website beim Verbinden, und eine spätere Adressänderung pausiert die Synchronisierung, bis ein Administrator sie bestätigt. Siehe [Umgebungen und Datensynchronisierung](#wordpress-vip-environments).

#### Native WordPress-Kommentare

Nach Abschluss des Setups wird das FastComments-Widget anstelle des Kommentarbereichs des Themes angezeigt. Anfragen an `wp-comments-post.php` und die Erstellung von Kommentaren über die WordPress-REST-API werden mit einer `403`-Antwort abgelehnt. Kommentare werden in FastComments moderiert, und der Eintrag `Comments` im WordPress-Admin-Menü wird durch `FastComments` ersetzt.

Spam-Plugins, die das native WordPress-Kommentarformular filtern, wie z. B. Akismet, prüfen keine Kommentare, die über FastComments gepostet werden. FastComments verfügt über eine eigene [Spam-Erkennung](/guide-moderation.html#spam-detection).

Ein Beitrag mit deaktivierter Option `Allow comments` in WordPress zeigt seine vorhandenen Kommentare schreibgeschützt an, wenn das Theme seine Kommentarvorlage für diesen Beitrag ausgibt.