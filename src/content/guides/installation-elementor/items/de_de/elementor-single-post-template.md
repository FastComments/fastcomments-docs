Eine in Elementors Theme Builder erstellte Single-Post-Vorlage ersetzt die Vorlage des Themes für die Beiträge, auf die sie angewendet wird. Der Kommentarbereich des Themes ist nicht Teil einer Elementor-Vorlage, daher benötigt die Vorlage das Post-Comments-Widget von Elementor. Der Theme Builder und das Post-Comments-Widget erfordern Elementor Pro.

#### Das Post-Comments-Widget hinzufügen

1. Gehen Sie in der WordPress-Verwaltung zu `Elementor > Theme Builder`.
2. Wählen Sie die Single-Post-Vorlage aus und klicken Sie auf `Edit`. Um eine Vorlage zu erstellen, klicken Sie auf das Pluszeichen neben `Single Post`.
3. Ziehen Sie das `Post Comments`-Widget aus dem Widget-Panel an die Position, an der die Kommentare erscheinen sollen, z. B. unter das `Post Content`-Widget.
4. Lassen Sie im `Content`-Tab des Widgets `Skin` auf `Theme Comments` und `Source` auf `Current Post` eingestellt.
5. Klicken Sie auf `Publish`. Fügen Sie bei einer neuen Vorlage eine Anzeigebedingung hinzu, die die Beiträge auswählt, auf die sie angewendet wird, und klicken Sie auf `Save & Close`.

`Theme Comments` ist der einzige Skin, den das Widget hat. Er gibt die WordPress-Kommentarvorlage aus, die das FastComments-Plugin durch das FastComments-Widget ersetzt. Mit `Source` auf `Current Post` zeigt jeder Beitrag seinen eigenen Kommentar-Thread. Mit `Source` auf `Custom` zeigt jeder Beitrag, der die Vorlage verwendet, den Thread des einen Beitrags, den Sie auswählen.

Öffnen Sie einen veröffentlichten Beitrag, um das Ergebnis zu prüfen. Fügen Sie einer Vorlage nur ein Post-Comments-Widget hinzu, da das Plugin ein Kommentar-Widget pro Seite anzeigt.

#### Wenn die Vorlage nicht angewendet wird

Eine Single-Post-Vorlage gilt nur für Beiträge, die in ihren Seiteneinstellungen `Default Template` verwenden. Beiträge, die auf Canvas, Full Width oder eine andere Vorlage eingestellt sind, verwenden sie nicht, selbst wenn sie die Anzeigebedingungen erfüllen ([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).