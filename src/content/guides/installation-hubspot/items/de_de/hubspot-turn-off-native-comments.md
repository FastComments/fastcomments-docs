HubSpot-Blogkommentare werden pro Blog in den Blog-Einstellungen aktiviert oder deaktiviert. Deaktivieren Sie sie, bevor Sie FastComments hinzufügen, damit Beiträge nicht zwei Kommentarformulare anzeigen.

1. Klicken Sie in Ihrem HubSpot-Konto in der oberen Navigationsleiste auf das Einstellungssymbol.
2. Gehen Sie in der linken Seitenleiste zu `Content` > `Blog`.
3. Wenn das Konto mehr als einen Blog hat, wählen Sie den Blog im Dropdown-Menü `Current view` aus.
4. Klicken Sie auf den Tab `Comments`.
5. Deaktivieren Sie den Schalter `Turn on commenting`.
6. Klicken Sie auf `Save`.

Zum Bearbeiten der Blog-Einstellungen ist die Berechtigung „Website settings" in HubSpot erforderlich.

HubSpot-Blogbeitragsvorlagen geben das native Kommentarmodul innerhalb eines `{% if group.allow_comments %}`-Blocks aus, sodass das native Kommentarformular nicht mehr gerendert wird, sobald die Kommentarfunktion für den Blog deaktiviert ist.