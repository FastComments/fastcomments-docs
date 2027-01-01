#### Opdatering

Pluginet opdateres ved at erstatte dets mappe i repository'et. I en ny branch:

[inline-code-attrs-start title = 'Opdater FastComments-pluginet'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Push branchen og åbn pull requests som ved den første installation. Pluginet registrerer den nye version ved den første WordPress-forespørgsel efter deployment og opdaterer sine databasetabeller, hvis det er nødvendigt. Forbindelsen til FastComments og pluginets indstillinger bevares.

Panelet `Plugins` i VIP Dashboard viser tilgængelige opdateringer for deployede plugins ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Fjernelse

Deaktivering af pluginet fjerner forbindelsestokenet fra WordPress-databasen og afplanlægger sync-eventet. Denne kode køres kun, når pluginet deaktiveres på `Plugins`-skærmen. Fjernelse af linjen fra `plugin-loader.php` kører den ikke, og tokenet og det planlagte event forbliver i databasen.

For at fjerne et plugin, der blev aktiveret i kode:

1. Fjern linjen `wpcom_vip_load_plugin()` fra `/client-mu-plugins/plugin-loader.php` og deploy. Behold mappen `plugins/fastcomments`.
2. På `Plugins`-skærmen skal du klikke `Activate` under FastComments, hvis pluginet er inaktivt, og derefter klikke `Deactivate`.
3. Slet mappen `plugins/fastcomments` fra repository'et og deploy.

Kommentarer, der blev synkroniseret til WordPress, forbliver i WordPress-databasen, og temaets kommentarsektion vises igen. Kommentarer i din FastComments-konto slettes ikke. For først at kopiere seneste kommentarer til WordPress, skal du køre `Manually Sync`, før du fjerner pluginet.