På WordPress VIP kan plugins ikke installeres, opdateres eller slettes fra WordPress-admin. De tilføjes ved at committe deres filer til `/plugins`-mappen i applikationens wpcomvip GitHub-repository ([Tilføj et plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP beder om en separat pull request for hvert plugin.

Hvert miljø deployer fra én branch i repositoryet. Branchen vises i VIP Dashboardet under `Code > Repository Management` for det valgte miljø. I følgende kommandoer skal du erstatte `<repository>` med repository-navnet og `<non-production-branch>` med den branch, der deployer til et ikke-produktionsmiljø:

[inline-code-attrs-start title = 'Tilføj FastComments-pluginet'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Arkivet er den aktuelle udgivelse fra [wordpress.org](https://wordpress.org/plugins/fastcomments/). Det udpakkes til `plugins/fastcomments`, og pluginets hovedfil er `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Åbn en pull request fra `add/fastcomments` mod ikke-produktionsbranchen. Når den merges, deployes koden til det miljø. Efter test skal du åbne en anden pull request fra `add/fastcomments` mod den branch, der deployer til produktion.

Disse trin gælder for miljøer, der bruger Default Deployment. Et miljø, der bruger Custom Deployment, deployerer kode fra et andet repository. I så fald skal du tilføje pluginet til `/plugins`-mappen der.

#### Filsystem

Applikationscontainere på WordPress VIP er skrivebeskyttede, og plugins, der skriver filer til det lokale filsystem, fungerer ikke uden ændringer ([Plugin-inkompatibiliteter](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments-pluginet skriver ikke filer. Det gemmer sine indstillinger som WordPress-options og sin synkroniseringstilstand i to databasetabeller, `fastcomments_comment_ids` og `fastcomments_event_ids`, med sitens tabelpræfiks.

#### Udgående anmodninger

Al kommunikation mellem pluginet og FastComments er udgående HTTPS fra WordPress-serveren til `fastcomments.com`, eller `eu.fastcomments.com` for EU-konti, via WordPress HTTP API. FastComments åbner ikke indgående forbindelser til sitet.

Pluginet sender disse anmodninger under opsætning, når synkroniseringen kører, når en administrator bruger pluginets synkroniserings- og SSO-indstillinger, og, med SSO aktiveret, når en WordPress-bruger oprettes eller ændres. Det sender ikke anmodninger til FastComments under rendering af et opslag. Besøgendes browser indlæser kommentarerne.