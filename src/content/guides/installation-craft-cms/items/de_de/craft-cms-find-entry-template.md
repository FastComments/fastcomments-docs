Kanal- und Struktur-Abschnitte geben ihren Einträgen URLs über die Einstellung `Entry URI Format`. Wenn Craft eine Anfrage einem Eintrag zuordnet, rendert es die im Abschnitt festgelegte `Template` und stellt dieser Vorlage eine Variable `entry` bereit.

1. Gehen Sie im Control Panel zu `Settings` → `Sections`.
2. Klicken Sie auf den Abschnitt, dessen Einträge Kommentare haben sollen, z. B. einen Blog-Kanal.
3. Notieren Sie sich den Pfad in der Einstellung `Template` des Abschnitts. Die Vorlagendatei befindet sich im Ordner `templates/` des Projekts.

Wenn Sie das Widget zu dieser Vorlage hinzufügen, sind die Kommentare auf Einträge in diesem Abschnitt beschränkt. Um Kommentare zu Einträgen in mehreren Abschnitten hinzuzufügen, wiederholen Sie entweder den nächsten Schritt in der Vorlage jedes Abschnitts oder fügen Sie das Widget zu einem gemeinsamen Layout hinzu, wie in [Adding the Widget to a Shared Layout](#craft-cms-shared-layout) beschrieben.