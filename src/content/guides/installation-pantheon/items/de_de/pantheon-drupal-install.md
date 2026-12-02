Das FastComments-Modul ist auf [drupal.org/project/fcom](https://www.drupal.org/project/fcom) veröffentlicht. Es unterstützt Drupal 10 und 11 und benötigt PHP 8.1 oder neuer. Das Composer-Paket ist `drupal/fcom` und der Maschinenname des Moduls ist `fastcomments`. Es hängt nur von den Core-Modulen `user` und `field` ab.

#### Modul mit Integrated Composer hinzufügen

Drupal-Seiten auf Pantheons `drupal-composer-managed` Upstream verwenden Integrated Composer. Pantheon führt `composer install` aus, wenn Code gepusht wird, und nutzt dabei die committete `composer.lock`-Datei, sodass nur `composer.json` und `composer.lock` committet werden. Die Installation von Modulen über die Drupal-Admin-Oberfläche aktualisiert `composer.json` nicht, und auf diese Weise hinzugefügte Module werden beim nächsten Build entfernt.

1. Öffnen Sie im Pantheon Site Dashboard den Tab `Dev`, wählen Sie `Code` und stellen Sie den Verbindungsmodus auf `Git`.
2. Klicken Sie auf `Clone with Git` und führen Sie den Clone-Befehl in einem Terminal aus.
3. Fügen Sie im Clone das Modul hinzu und pushen Sie die Änderung:

[inline-code-attrs-start title = 'FastComments-Modul hinzufügen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Die Dev-Umgebung verfolgt den `master`-Branch. Pantheon führt Composer aus und deployt die Änderung nach Dev.

#### Auf Dev aktivieren und konfigurieren

Aktivieren Sie das Modul mit Terminus oder über `Extend` (`/admin/modules`) auf der Dev-Seite:

[inline-code-attrs-start title = 'Modul auf Dev aktivieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Konfigurieren Sie die Tenant ID, das API Secret und den SSO-Modus unter `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) und fügen Sie das Feld `FastComments` zu den Inhaltstypen hinzu. Diese Schritte sowie die Optionen zum Speichern des API Secret außerhalb der Datenbank sind in der [Drupal-Anleitung](/guide-installation-drupal.html) beschrieben.

#### Auf Test und Live deployen

1. Öffnen Sie den Tab `Test`, wählen Sie `Deploys` und klicken Sie auf `Deploy Code from Development to Test Environment`.
2. Öffnen Sie den Tab `Live`, wählen Sie `Deploys` und klicken Sie auf `Deploy Code from Test to Live Environment`.

Ein Deploy überträgt nur Code. Der Modulstatus und die Modulkonfiguration werden in der Datenbank jeder Umgebung gespeichert. Aktivieren und konfigurieren Sie das Modul auf Test und Live oder deployen Sie die Konfiguration mit Ihrem Configuration-Management-Workflow:

[inline-code-attrs-start title = 'Modul auf Live aktivieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Das Modul verwendet keinen Drupal-Cron, daher hat Pantheons stündlicher Cron keinen Einfluss darauf. Das Widget lädt Kommentare im Browser von FastComments, wenn eine Seite aufgerufen wird.

#### Webhook-URL

Die Einstellungsseite des Moduls zeigt eine Webhook-URL (`/fastcomments/webhook`), die auf der [FastComments-Webhooks-Seite](https://fastcomments.com/auth/my-account/manage-data/webhooks) für Kommentar-Benachrichtigungs-E-Mails konfiguriert werden muss. Die URL wird aus der Domain der Umgebung gebildet, in der die Einstellungsseite geöffnet wird. Öffnen Sie die Einstellungsseite auf Live mit der benutzerdefinierten Domain der Website, damit der Webhook auf Live und nicht auf eine `pantheonsite.io`-Domain zeigt.