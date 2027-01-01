#### Aktualisierung

Das Plugin wird aktualisiert, indem sein Verzeichnis im Repository ersetzt wird. In einem neuen Branch:

[inline-code-attrs-start title = 'FastComments-Plugin aktualisieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Pushen Sie den Branch und öffnen Sie Pull-Requests wie bei der ersten Installation. Das Plugin erkennt die neue Version bei der ersten WordPress-Anfrage nach dem Deployment und aktualisiert bei Bedarf seine Datenbanktabellen. Die Verbindung zu FastComments und die Plugin-Einstellungen bleiben erhalten.

Das `Plugins`-Panel des VIP Dashboard listet verfügbare Updates für bereitgestellte Plugins auf ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Entfernen

Die Deaktivierung des Plugins entfernt das Verbindungstoken aus der WordPress-Datenbank und hebt die Planung des Sync-Ereignisses auf. Dieser Code wird nur ausgeführt, wenn das Plugin auf dem `Plugins`-Bildschirm deaktiviert wird. Das Entfernen der Zeile aus `plugin-loader.php` führt ihn nicht aus, und das Token sowie das geplante Ereignis bleiben in der Datenbank.

So entfernen Sie ein Plugin, das im Code aktiviert wurde:

1. Entfernen Sie die Zeile `wpcom_vip_load_plugin()` aus `/client-mu-plugins/plugin-loader.php` und deployen Sie. Behalten Sie das Verzeichnis `plugins/fastcomments` bei.
2. Klicken Sie auf dem `Plugins`-Bildschirm unter FastComments auf `Activate`, falls das Plugin inaktiv ist, und klicken Sie dann auf `Deactivate`.
3. Löschen Sie das Verzeichnis `plugins/fastcomments` aus dem Repository und deployen Sie.

Kommentare, die zu WordPress synchronisiert wurden, bleiben in der WordPress-Datenbank, und der Kommentarbereich des Themes wird wieder angezeigt. Kommentare in Ihrem FastComments-Konto werden nicht gelöscht. Um zuerst aktuelle Kommentare zu WordPress zu kopieren, führen Sie `Manually Sync` aus, bevor Sie das Plugin entfernen.