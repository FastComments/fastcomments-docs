Kommentare werden auf der FastComments-Seite [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) moderiert, nicht auf dem Bildschirm `Comments` in der WordPress-Verwaltung. Die FastComments-Plugin-Seite in der WordPress-Verwaltung verlinkt dorthin. Die vollständige Referenz ist der [Moderations-Leitfaden](/guide-moderation.html).

#### Festlegen, wie viel geprüft wird

Die Anzahl der Kommentare, die geprüft werden müssen, hängt von den Freigabe-Einstellungen auf der Seite [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) ab:

- `Automatically Approve Comments` zeigt Kommentare sofort nach dem Posten an, sofern sie nicht als Spam erkannt werden. Ist diese Einstellung deaktiviert, bleibt jeder Kommentar verborgen, bis ein Moderator ihn freigibt.
- `Only Auto Approve For Approved Users` erfordert nur die Freigabe des ersten Kommentars eines Kommentators. Nachdem einer seiner Kommentare freigegeben wurde, werden seine späteren Kommentare ohne Prüfung angezeigt.
- `Only Auto Approve Verified Comments` erfordert nur für Kommentare von Kommentatoren eine Freigabe, die ihre E-Mail-Adresse nicht verifiziert haben.
- `Automatically Un-Approve Flagged Comments` blendet einen Kommentar aus, nachdem er von der von Ihnen festgelegten Anzahl an Lesern gemeldet wurde, damit Leser einen Kommentar entfernen können, bevor ein Moderator ihn sieht.

Diese Einstellungen werden in [How Approvals Work](/guide-moderation.html#moderation-approvals) und [Flagging](/guide-moderation.html#flagging) beschrieben.

#### Abarbeiten der Warteschlange

- Massenaktionen genehmigen, löschen, als Spam markieren oder als geprüft markieren alle ausgewählten Kommentare. `Select All` kann auf alle Kommentare erweitert werden, die dem aktuellen Filter entsprechen, nicht nur auf die Kommentare der aktuellen Seite. Siehe [Bulk Actions](/guide-moderation.html#bulk-actions).
- Ein Kommentator kann über jeden seiner Kommentare gesperrt werden, per E-Mail-Adresse oder IP-Adresse, entweder dauerhaft oder mit einem Shadow-Ban. Siehe [Banning Users](/guide-moderation.html#banning-users).
- Die Moderationsseite verfügt über [Tastaturkürzel](/guide-moderation.html#keyboard-shortcuts), [Filter](/guide-moderation.html#filters) und [Suche](/guide-moderation.html#search).
- Schimpfwörter werden automatisch maskiert, und zwar über eine schwarze Wortliste, die Sie bearbeiten können. Siehe [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderationsaktionen greifen sofort für Besucher, die die Seite geöffnet haben. Der WP-Engine-Cache muss nicht geleert werden, da Kommentare nicht Teil des zwischengespeicherten HTML sind.

#### Moderation per E-Mail

Administratoren und Moderatoren können täglich, wöchentlich oder monatlich eine Zusammenfassungs-E-Mail erhalten. Die Zusammenfassung listet die drei neuesten Kommentare auf, die geprüft werden müssen. Jeder davon enthält Links, um ihn zu genehmigen, als Spam zu markieren oder ihn zur Beantwortung zu öffnen, ohne sich vorher anzumelden. Die Häufigkeit wird auf der Seite [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) festgelegt. Siehe [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Diese E-Mails werden von FastComments gesendet und nutzen nicht die E-Mail-Konfiguration der WordPress-Seite.

#### Moderation direkt im Beitrag

Ein angemeldeter Moderator kann über den Kommentar-Thread im Beitrag selbst auf einen Kommentar reagieren: anpinnen, bearbeiten, löschen, löschen und den Kommentator sperren, freigeben oder ausblenden sowie als Spam oder Nicht-Spam markieren. `Close Thread` im Menü am oberen Rand des Kommentarbereichs stoppt neue Kommentare zu diesem Beitrag. Siehe [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Ein Beitrag mit deaktivierter Option `Allow comments` im WordPress-Editor zeigt seine vorhandenen Kommentare schreibgeschützt an.

#### Aufteilung der Arbeit

- Moderatoren werden mit Name und E-Mail-Adresse auf der Seite [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) hinzugefügt. Sie benötigen kein WordPress-Konto auf der WP-Engine-Seite. Siehe [Adding Moderators](/guide-moderation.html#moderators-adding).
- Wenn die SSO-Option des Plugins aktiviert ist, werden WordPress-Benutzer mit ihrem WordPress-Konto beim Kommentar-Widget angemeldet. Fügen Sie Ihre WordPress-Administratoren zu [Users & Administrators](https://fastcomments.com/auth/my-account/users) und Ihre Moderatoren zu Comment Moderators mit denselben E-Mail-Adressen hinzu.
- Die Moderatoren-Seite zeigt für jeden Moderator die Anzahl der genehmigten, geprüften, gelöschten, bearbeiteten und als Spam markierten Kommentare sowie die Anzahl der gesperrten Benutzer. Siehe [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) beschränken, welche Kommentare ein Moderator sieht.

#### Automatisierte und verwaltete Moderation

[AI Agents](/guide-ai-agents.html) reagieren auf Ereignisse wie einen neuen Kommentar oder einen Meldungsschwellenwert und können Spam markieren, Benutzer sperren und Antworten schreiben. Jeder Agent startet im Testlauf-Modus (Dry Run), in dem er die Aktionen, die er ausführen würde, aufzeichnet, ohne sie auszuführen.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) ist die Moderation Ihrer Warteschlange durch FastComments-Moderatoren gemäß Ihren Richtlinien.