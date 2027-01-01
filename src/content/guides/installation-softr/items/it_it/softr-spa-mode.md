Le app Softr Classic hanno una modalità single-page application (SPA) in `Settings`, `Advanced`. È disattivata per impostazione predefinita. Quando è attiva, l'app passa da una pagina all'altra senza ricaricare l'intera pagina.

In modalità SPA, il codice nell'header e nel footer a livello di app viene eseguito una sola volta, al primo caricamento della pagina. Mantieni il codice FastComments nel blocco Custom Code di ogni pagina e non spostarlo nelle impostazioni del codice personalizzato a livello di app.

Lo script FastComments rimuove il widget quando il suo elemento viene rimosso dalla pagina, quindi gli snippet in questa guida non necessitano di codice di pulizia.