Cada vez que un instructor añade FastComments a una Página, Cuestionario, Anuncio o Módulo, FastComments pregunta qué estilo de comentarios usar. Estos son los mismos tres estilos que nuestros plugins de Moodle, Open LMS, Chamilo y Open edX.

<div class="screenshot white-bg">
    <div class="title">Elegir un estilo de comentarios en Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="El selector de estilo de comentarios de FastComments dentro del diálogo Canvas Link Resource from External Tool" />
</div>

#### Comments

Una discusión en hilo. Los usuarios publican comentarios, responden, votan y usan menciones. **Comments** está seleccionado por defecto y añade el mismo hilo de comentarios que las versiones anteriores de la integración, por lo que los instructores que solo quieren comentarios hacen clic en **Add** y ya está.

Los comentarios debajo de las tareas (la ubicación de **Assignment View**) siempre usan este estilo. Allí no se pregunta nada.

#### Collab Chat

Para la anotación social de una lectura. El instructor le da un título a la lectura y pega su texto (desde un documento, una página web o cualquier otro lugar). Los encabezados, listas, enlaces, tablas y formato se conservan. Las imágenes se conservan cuando se cargan a través de `https`.

Los estudiantes abren la lectura en Canvas, resaltan cualquier pasaje y discuten ese pasaje en un chat que se abre justo al lado. Todos en el curso ven los pasajes resaltados y pueden unirse a cada discusión. Una barra sobre la lectura muestra cuántas discusiones hay y quién está en línea.

<div class="screenshot white-bg">
    <div class="title">Una lectura de Collab Chat en un Módulo de Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Una lectura en Canvas con un pasaje resaltado y la barra de Collab Chat mostrando una discusión" />
</div>

#### Collab Chat + Comments

La misma lectura con discusiones en línea, más una sección de comentarios en hilo debajo para discutir la lectura como un todo.

#### Notas sobre las lecturas

- **Cada ubicación tiene sus propias discusiones.** Una lectura añadida a dos cursos, o copiada al curso del siguiente trimestre, comienza con discusiones nuevas en cada uno. El texto de la lectura es compartido.
- **Añade una nueva lectura para los cambios.** Los resaltados están anclados al texto exacto de la lectura. Una vez que los estudiantes hayan comenzado a discutirla, añade una nueva lectura para una versión revisada en lugar de esperar que las discusiones antiguas se trasladen.
- **El contenido pegado se limpia.** Los scripts, estilos, marcos incrustados y cualquier otra cosa que no sea formato de documento simple se eliminan cuando se guarda la lectura. Las lecturas pueden tener hasta unos 500 KB de texto después de la limpieza.
- **Las imágenes se cargan desde su servidor original.** Una imagen pegada en una lectura se carga desde donde esté alojada, sin enviar la dirección de la página de Canvas, pero ese servidor sí ve la dirección IP del estudiante. Usa imágenes de servidores en los que tu institución confíe.