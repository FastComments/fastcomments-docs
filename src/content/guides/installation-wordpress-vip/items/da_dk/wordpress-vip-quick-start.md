1. Tilføj FastComments-pluginet til `/plugins`-mappen i applikationens wpcomvip GitHub-repository, som beskrevet i [Tilføj pluginet til repositoryet](#wordpress-vip-add-plugin).
2. Aktivér det ved at tilføje `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` til `/client-mu-plugins/plugin-loader.php`.
3. For at forhindre kopier af produktionsdatabasen i at poste til produktionskommentartråde, skal du definere `FASTCOMMENTS_SAFE_MODE` for ikke-produktionsmiljøer i `/vip-config/vip-config.php`, som beskrevet i [Miljøer og datasynkronisering](#wordpress-vip-environments).
4. Merge ændringerne til den branch, der deployer til et ikke-produktionsmiljø, test dem, og merge dem derefter til den branch, der deployer til produktion.
5. I WordPress-administrationen for produktionsmiljøet skal du klikke på `FastComments` i menuen og gennemføre opsætningen.
6. Tilføj sitets domæner på [domænekonfigurationssiden](https://fastcomments.com/auth/my-account/configure-domains).
7. Ryd sidecachen for indlæg, der straks skal vise den nye kommentarsektion. Andre sider opdateres, når deres cache-post udløber, som standard efter 30 minutter.