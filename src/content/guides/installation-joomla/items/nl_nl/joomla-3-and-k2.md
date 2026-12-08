Sites die nog Joomla 3.9 of 3.10 draaien gebruiken een apart pakket, FastComments for Joomla 3. Het heeft dezelfde functies, instellingen en thread-identificatoren als het pakket voor Joomla 4.4 en later, en vervangt ook K2's eigen reacties op K2-items.

Het vereist Joomla 3.9 of 3.10 en PHP 5.6 of later. K2 is optioneel.

## Installeer het Joomla 3-pakket

1. Download `pkg_fastcomments-joomla3-<version>.zip` van de [laatste Joomla 3-release](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. Ga in de Joomla-beheeromgeving naar `Extensions > Manage > Install` en upload de ZIP.
3. Volg de link in het bevestigingsbericht naar de instellingen van **Content - FastComments**, vul je Tenant ID in en sla op.

Het pakket installeert de **Content - FastComments**-plugin, een **K2 - FastComments**-plugin en dezelfde vier modules. Beide plugins zijn bij installatie ingeschakeld. Nieuwe versies verschijnen onder `Extensions > Manage > Update`.

## K2-items

Met K2 geïnstalleerd, toont FastComments zich in plaats van K2's eigen reacties op elk K2-item, en worden reactietellingen getoond in K2-lijsten. De K2-plugin gebruikt de instellingen van **Content - FastComments** en volgt K2's eigen **Comments**-opties per categorie en item: een item met reacties uitgeschakeld krijgt geen widget en geen telling. Paginasynchronisatie en e-mails van auteurs werken voor K2-items net als voor artikelen.

Het **K2**-tabblad van **Content - FastComments** stelt de thread-identificator van elk item in. **Item ID**, de standaardinstelling, benoemt de thread naar de kale K2-item-ID, zoals `9263`. De Disqus- en JComments K2-plugins gebruiken dezelfde identificator. **k2-item-ID** benoemt deze in plaats daarvan `k2-item-9263`.

## K2-reacties verplaatsen van Disqus

Als je K2-items de Disqus-plugin gebruikten, laat **K2 Thread Identifier** op **Item ID** staan. Importeer vervolgens je Disqus-export onder [Import](https://fastcomments.com/auth/my-account/manage-data/import) in je FastComments-account en vink **Use Disqus Identifiers instead of page URLs** aan. Elk K2-item toont dan zijn oude Disqus-reacties.

## Upgraden naar Joomla 4.4 of later

Het Joomla 3-pakket blijft werken nadat de core van de site is geüpgraded naar Joomla 4.4, en Joomla biedt vervolgens het pakket voor Joomla 4.4 en later aan onder `System > Update > Extensions`. Je kunt het ook [downloaden](https://github.com/FastComments/fastcomments-joomla/releases/latest) en over het Joomla 3-pakket heen installeren. Het behoudt de plugin-instellingen, en artikelen behouden hun thread-identificatoren en reacties.

<sup>Let op!</sup> K2 draait alleen op Joomla 3, dus K2-items hebben een nieuw thuis nodig, zoals Joomla-artikelen, vóór de upgrade. Om de reacties van een item te behouden na verplaatsing, stel de **Thread Identifier** van het nieuwe artikel in op de oude identificator van het item.

De broncode en releases staan op [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).