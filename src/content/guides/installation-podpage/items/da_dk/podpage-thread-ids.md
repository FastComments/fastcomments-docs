Hver side har sin egen kommentartråd. Som standard identificerer widgetten tråden via sidens URL, så den samme kode kan indsættes på mere end én brugerdefineret side.

Ændring af sidens slug, eller tilknytning af et brugerdefineret domæne til sitet, ændrer sidens URL. Siden viser derefter en ny, tom tråd. For at beholde den samme tråd, når URL'en ændres, skal du sætte `urlId` til en fast værdi:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage-kode med et fast tråd-ID'; code-example-end]

Brug en anden `urlId`-værdi på hver side. Sider med samme værdi viser de samme kommentarer. Sæt værdien, før siden modtager kommentarer, da kommentarer, der er skrevet under sidens URL, ikke vises under en ny `urlId`.

Se [urlId-dokumentationen](/guide-customizations-and-configuration.html#url-id) for mere information.