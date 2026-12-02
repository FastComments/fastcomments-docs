Il modulo FastComments è pubblicato su [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Supporta Drupal 10 e 11 e richiede PHP 8.1 o successivo. Il pacchetto Composer è `drupal/fcom` e il nome macchina del modulo è `fastcomments`. Dipende solo dai moduli core `user` e `field`.

#### Aggiungere il modulo con Integrated Composer

I siti Drupal sull'upstream `drupal-composer-managed` di Pantheon utilizzano Integrated Composer. Pantheon esegue `composer install` quando il codice viene inviato, utilizzando il `composer.lock` committato, quindi vengono committati solo `composer.json` e `composer.lock`. L'installazione di moduli dall'interfaccia di amministrazione di Drupal non aggiorna `composer.json`, e i moduli aggiunti in questo modo vengono rimossi dalla build successiva.

1. Nel Site Dashboard di Pantheon, apri la scheda `Dev`, seleziona `Code` e imposta la modalità di connessione su `Git`.
2. Fai clic su `Clone with Git` ed esegui il comando di clone in un terminale.
3. Nel clone, aggiungi il modulo e invia la modifica:

[inline-code-attrs-start title = 'Aggiungere il modulo FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

L'ambiente Dev segue il ramo `master`. Pantheon esegue Composer e distribuisce la modifica su Dev.

#### Abilitare e configurare su Dev

Abilita il modulo con Terminus, oppure da `Extend` (`/admin/modules`) sul sito Dev:

[inline-code-attrs-start title = 'Abilitare il modulo su Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configura il Tenant ID, l'API Secret e la modalità SSO in `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), e aggiungi il campo `FastComments` ai tipi di contenuto. Questi passaggi, e le opzioni per memorizzare l'API Secret fuori dal database, sono descritti nella [guida Drupal](/guide-installation-drupal.html).

#### Distribuire su Test e Live

1. Apri la scheda `Test`, seleziona `Deploys` e fai clic su `Deploy Code from Development to Test Environment`.
2. Apri la scheda `Live`, seleziona `Deploys` e fai clic su `Deploy Code from Test to Live Environment`.

Una distribuzione sposta solo il codice. Lo stato dei moduli e la configurazione dei moduli sono memorizzati nel database di ciascun ambiente. Abilita e configura il modulo su Test e Live, oppure distribuisci la configurazione con il tuo flusso di lavoro di gestione della configurazione:

[inline-code-attrs-start title = 'Abilitare il modulo su Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Il modulo non utilizza il cron di Drupal, quindi il cron orario di Pantheon non lo influisce. Il widget carica i commenti da FastComments nel browser quando una pagina viene visualizzata.

#### URL del Webhook

La pagina delle impostazioni del modulo mostra un URL webhook (`/fastcomments/webhook`) da configurare nella [pagina dei webhook di FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) per le email di notifica dei commenti. L'URL è costruito a partire dal dominio dell'ambiente in cui è aperta la pagina delle impostazioni. Apri la pagina delle impostazioni su Live con il dominio personalizzato del sito, in modo che il webhook punti a Live e non a un dominio `pantheonsite.io`.