Cada página tiene su propio hilo de comentarios. Por defecto, el widget identifica el hilo por la URL de la página, por lo que el mismo código puede pegarse en más de una página personalizada.

Cambiar el slug de la página, o conectar un dominio personalizado al sitio, cambia la URL de la página. La página mostrará entonces un hilo nuevo y vacío. Para mantener el mismo hilo cuando cambie la URL, establezca `urlId` con un valor fijo:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Código de FastComments Podpage con un ID de hilo fijo'; code-example-end]

Use un valor de `urlId` diferente en cada página. Las páginas con el mismo valor muestran los mismos comentarios. Establezca el valor antes de que la página reciba comentarios, porque los comentarios dejados bajo la URL de la página no aparecerán bajo un nuevo `urlId`.

Consulte la [documentación de urlId](/guide-customizations-and-configuration.html#url-id) para más información.