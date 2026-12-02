Das Styling und Verhalten des Widgets kann an Ihre Website angepasst werden – entweder über die FastComments Widget-Anpassungsseite oder durch Hinzufügen von Optionen zum Konfigurationsobjekt im Snippet.

Siehe die [Anpassungsdokumentation](/guide-customizations-and-configuration.html) für die verfügbaren Optionen.

Um angemeldete Craft-Benutzer als Kommentarautoren anzuzeigen, verwenden Sie [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). Der SSO-Verifizierungs-Hash ist ein HMAC-SHA256-Hash, der mit Ihrem FastComments API-Secret berechnet wird. Er muss daher im serverseitigen PHP-Code generiert und an das Template übergeben werden. Berechnen Sie ihn nicht im Browser-JavaScript und geben Sie das API-Secret nicht in der Ausgabe eines Templates preis.