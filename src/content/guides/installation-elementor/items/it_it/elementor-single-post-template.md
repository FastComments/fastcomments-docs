Un template Single Post creato nel Theme Builder di Elementor sostituisce il template del tema per i post a cui si applica. La sezione commenti del tema non fa parte di un template Elementor, quindi il template ha bisogno del widget Post Comments di Elementor. Il Theme Builder e il widget Post Comments richiedono Elementor Pro.

#### Aggiungere il widget Post Comments

1. Nell'amministrazione di WordPress, vai su `Elementor > Theme Builder`.
2. Seleziona il template Single Post e clicca su `Edit`. Per creare un template, clicca sul segno più accanto a `Single Post`.
3. Trascina il widget `Post Comments` dal pannello dei widget nella posizione in cui devono apparire i commenti, ad esempio sotto il widget `Post Content`.
4. Nella scheda `Content` del widget, lascia `Skin` impostato su `Theme Comments` e `Source` impostato su `Current Post`.
5. Clicca su `Publish`. Per un nuovo template, aggiungi una condizione di visualizzazione che selezioni i post a cui si applica, e clicca su `Save & Close`.

`Theme Comments` è l'unica skin disponibile per il widget. Restituisce il template dei commenti di WordPress, che il plugin FastComments sostituisce con il widget FastComments. Con `Source` impostato su `Current Post`, ogni post mostra il proprio thread di commenti. Con `Source` impostato su `Custom`, ogni post che utilizza il template mostra il thread dell'unico post che selezioni.

Apri un post pubblicato per verificare il risultato. Aggiungi un solo widget Post Comments a un template, perché il plugin visualizza un widget di commenti per pagina.

#### Se il template non viene applicato

Un template Single Post si applica solo ai post che utilizzano `Default Template` nelle impostazioni della pagina. I post impostati su Canvas, Full Width o un altro template non lo utilizzano, anche se corrispondono alle condizioni di visualizzazione ([Creare un template Single Post](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).