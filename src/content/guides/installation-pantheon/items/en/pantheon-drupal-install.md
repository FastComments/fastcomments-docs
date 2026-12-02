The FastComments module is published at [drupal.org/project/fcom](https://www.drupal.org/project/fcom). It supports Drupal 10 and 11 and requires PHP 8.1 or newer. The Composer package is `drupal/fcom` and the module's machine name is `fastcomments`. It depends only on the core `user` and `field` modules.

#### Add the Module with Integrated Composer

Drupal sites on Pantheon's `drupal-composer-managed` upstream use Integrated Composer. Pantheon runs `composer install` when code is pushed, using the committed `composer.lock`, so only `composer.json` and `composer.lock` are committed. Installing modules from the Drupal admin interface does not update `composer.json`, and modules added that way are removed by the next build.

1. In the Pantheon Site Dashboard, open the `Dev` tab, select `Code`, and set the connection mode to `Git`.
2. Click `Clone with Git` and run the clone command in a terminal.
3. In the clone, add the module and push the change:

[inline-code-attrs-start title = 'Add the FastComments Module'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

The Dev environment tracks the `master` branch. Pantheon runs Composer and deploys the change to Dev.

#### Enable and Configure on Dev

Enable the module with Terminus, or from `Extend` (`/admin/modules`) on the Dev site:

[inline-code-attrs-start title = 'Enable the Module on Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configure the Tenant ID, API Secret, and SSO mode at `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), and add the `FastComments` field to content types. These steps, and the options for storing the API Secret outside the database, are described in the [Drupal guide](/guide-installation-drupal.html).

#### Deploy to Test and Live

1. Open the `Test` tab, select `Deploys`, and click `Deploy Code from Development to Test Environment`.
2. Open the `Live` tab, select `Deploys`, and click `Deploy Code from Test to Live Environment`.

A deploy moves code only. Module status and module configuration are stored in each environment's database. Enable and configure the module on Test and Live, or deploy the configuration with your configuration management workflow:

[inline-code-attrs-start title = 'Enable the Module on Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

The module does not use Drupal cron, so Pantheon's hourly cron does not affect it. The widget loads comments from FastComments in the browser when a page is viewed.

#### Webhook URL

The module's settings page shows a webhook URL (`/fastcomments/webhook`) to configure in the [FastComments webhooks page](https://fastcomments.com/auth/my-account/manage-data/webhooks) for comment notification emails. The URL is built from the domain of the environment the settings page is opened on. Open the settings page on Live with the site's custom domain, so the webhook points to Live and not to a `pantheonsite.io` domain.
