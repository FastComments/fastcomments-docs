Una plantilla de Single Post creada en el Theme Builder de Elementor reemplaza la plantilla del tema para las entradas a las que se aplica. La sección de comentarios del tema no forma parte de una plantilla de Elementor, por lo que la plantilla necesita el widget Post Comments de Elementor. El Theme Builder y el widget Post Comments requieren Elementor Pro.

#### Añadir el widget Post Comments

1. En el administrador de WordPress, ve a `Elementor > Theme Builder`.
2. Selecciona la plantilla Single Post y haz clic en `Edit`. Para crear una plantilla, haz clic en el signo más junto a `Single Post`.
3. Arrastra el widget `Post Comments` desde el panel de widgets a la posición donde deben aparecer los comentarios, por ejemplo debajo del widget `Post Content`.
4. En la pestaña `Content` del widget, deja `Skin` configurado como `Theme Comments` y `Source` configurado como `Current Post`.
5. Haz clic en `Publish`. Para una plantilla nueva, añade una condición de visualización que seleccione las entradas a las que se aplica y haz clic en `Save & Close`.

`Theme Comments` es el único skin que tiene el widget. Genera la plantilla de comentarios de WordPress, que el plugin de FastComments reemplaza con el widget de FastComments. Con `Source` configurado como `Current Post`, cada entrada muestra su propio hilo de comentarios. Con `Source` configurado como `Custom`, cada entrada que use la plantilla muestra el hilo de la única entrada que selecciones.

Abre una entrada publicada para comprobar el resultado. Añade solo un widget Post Comments a una plantilla, porque el plugin muestra un widget de comentarios por página.

#### Si la plantilla no se aplica

Una plantilla Single Post solo se aplica a las entradas que usan `Default Template` en la configuración de su página. Las entradas configuradas como Canvas, Full Width u otra plantilla no la utilizan, incluso si coinciden con las condiciones de visualización ([Crear una plantilla Single Post](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).