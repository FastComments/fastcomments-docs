En HTML-widget, der placeres i sidehoved eller sidefod på et Duda-site, vises på alle sider af sitet.

Åbn sitet i Duda-editoren. I sidepanelet klikkes på `Add`, derefter på `Elements`. Søg efter `HTML`, og træk HTML-widgetten ind i en række eller kolonne i sitets sidefod.

Højreklik på widgetten og vælg `Edit Content`. I flex-tilstand eller Editor 2.0 åbnes indholdseditoren fra widgettens flydende menu. Indsæt følgende kode i indholdseditoren:

[code-example-start config = {}; title = 'FastComments Duda-kode til alle sider'; code-example-end]

Udgiv sitet. Hver side har sin egen kommentartråd, fordi widgetten identificerer tråden ud fra sidens URL.

Widgetten vises også på sider, hvor kommentarer ikke ønskes, f.eks. en kontaktside. For kun at vise kommentarer på udvalgte sider, brug i stedet metoden [specifik side](#duda-page-step-1).