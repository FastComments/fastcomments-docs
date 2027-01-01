Kør opsætningen på produktionsmiljøet, fordi dets database indeholder sitets nuværende kommentarer.

I WordPress-administrationen skal du klikke på `FastComments` i menuen. Opsætningen kræver en bruger med `manage_options`-rettigheden, f.eks. en administrator. Den spørger, om din konto er i EU, forbinder sitet med en FastComments-konto og kan uploade sitets eksisterende WordPress-kommentarer. Lad opsætningssiden stå åben, indtil uploaden er færdig. Hvert trin i opsætningen er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

Hvis sitet endnu ikke er blevet lanceret, skal du indstille dets brugerdefinerede domæne som primært domæne, før du kører opsætningen. Pluginnet gemmer sitets adresse, når det forbindes, og en senere ændring af adressen sætter synkroniseringen på pause, indtil en administrator bekræfter den. Se [Miljøer og datasynkronisering](#wordpress-vip-environments).

#### Native WordPress-kommentarer

Når opsætningen er fuldført, vises FastComments-widgetten i stedet for temaets kommentarsektion. Anmodninger til `wp-comments-post.php` og oprettelse af kommentarer via WordPress REST API afvises med et `403`-svar. Kommentarer modereres i FastComments, og punktet `Comments` i WordPress-administrationsmenuen erstattes af `FastComments`.

Spam-plugins, der filtrerer den native WordPress-kommentarformular, f.eks. Akismet, tjekker ikke kommentarer, der sendes via FastComments. FastComments har sin egen [spamdetektering](/guide-moderation.html#spam-detection).

Et indlæg med `Allow comments` slået fra i WordPress viser sine eksisterende kommentarer som skrivebeskyttede, hvis temaet udsender sin kommentarskabelon for det pågældende indlæg.