Una vez completada la configuración de FastComments, los comentarios ya no se envían a WordPress. El widget envía cada comentario desde el navegador del visitante a FastComments, donde se comprueba si es spam antes de mostrarse.

#### Endpoints nativos de comentarios de WordPress

El plugin bloquea las dos formas nativas de enviar un comentario a WordPress. Las solicitudes a `wp-comments-post.php` y la creación de comentarios a través de la REST API de WordPress se rechazan con una respuesta `403`. Los bots que publican directamente en estos endpoints ya no añaden filas a la tabla `wp_comments`.

Los plugins de spam que filtran el formulario nativo de comentarios de WordPress, como Akismet, no comprueban los comentarios publicados a través de FastComments. El filtrado de spam lo realiza FastComments en su lugar.

#### Comentarios importados desde WordPress

La importación durante la configuración conserva el estado que cada comentario tenía en WordPress:

- Los comentarios marcados como spam en WordPress se importan como spam y permanecen ocultos.
- Los comentarios pendientes de moderación se importan como no aprobados y permanecen ocultos.
- Los comentarios en la papelera no se importan.

#### Detección de spam

La detección de spam está habilitada por defecto y se ejecuta cuando se publica un comentario. Un comentario detectado como spam permanece oculto hasta que un moderador lo marque como `Not Spam`. Los comentarios de administradores y moderadores no se comprueban.

El detector aprende de la moderación. Marcar un comentario como `Spam`, o marcar un comentario detectado como `Not Spam`, lo entrena. La configuración `Spam Filter` selecciona qué detector se utiliza:

- `Naïve Bayes (Shared)`: un clasificador entrenado por todas las cuentas de FastComments.
- `Naïve Bayes (Isolated)`: un clasificador entrenado únicamente por las acciones de moderación de tu cuenta.
- `LLM`: un modelo de lenguaje de gran tamaño. Esta opción está disponible en Flex, donde se factura por los tokens utilizados, y en Unlimited, donde está incluida.

FastComments también mantiene un factor de confianza para cada comentarista del sitio, basado en factores como cuánto tiempo llevan comentando, cuántos comentarios tienen y si sus comentarios han sido fijados. El filtro de spam es menos estricto con los comentaristas que tienen un factor de confianza alto.

Los detectores y el factor de confianza se describen en [Detección de spam](/guide-moderation.html#spam-detection).

#### Configuración para un alto volumen de spam

Las siguientes configuraciones se encuentran en la página de [Configuración de moderación de comentarios](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` rechaza un comentario que parece spam y pide al comentarista que lo modifique. El comentario no se guarda y no entra en la cola de moderación.
- `How to Handle Repeat Comments` permite los comentarios repetidos, los bloquea o los marca como spam y los retiene para moderación.
- `Only Auto Approve Verified Comments` oculta los comentarios de comentaristas que no han verificado su dirección de correo electrónico hasta que un moderador los apruebe.
- `Automatically Remove Unverified Comments` elimina los comentarios que siguen sin verificar después de un período que tú eliges. Los comentarios sin verificar que un moderador aprobó se conservan.
- `Automatically Send Profane Comments to Spam` oculta los comentarios que coinciden con la lista negra de palabras y los marca como spam, en lugar de ocultar las palabras coincidentes.

#### Spam y la caché de página

Los comentarios son cargados por el widget en el navegador y no forman parte del HTML que WP Engine almacena en caché. Un comentario marcado como spam o eliminado desaparece de la página sin necesidad de limpiar la caché.