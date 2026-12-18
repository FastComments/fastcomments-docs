Cada vez que un instructor añade FastComments a través del editor del LMS o del selector de contenido (una ubicación de LTI Deep Linking), FastComments pregunta qué estilo de comentarios utilizar. Estos son los mismos tres estilos que nuestros plugins de Moodle, Open LMS, Chamilo y Open edX.

<div class="screenshot white-bg">
    <div class="title">El selector de estilo de comentarios</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="El selector de estilo de comentarios de FastComments con las opciones Comments, Collab Chat y Collab Chat + Comments" />
</div>

#### Comments

Una discusión en hilo. Los usuarios publican comentarios, responden, votan y usan menciones. **Comments** está seleccionado por defecto y añade el mismo hilo de comentarios que las versiones anteriores de la integración.

Los lanzamientos que no pasan por el selector, como una actividad de FastComments añadida desde el selector de actividades de Moodle, siempre utilizan este estilo.

#### Collab Chat

Para la anotación social de una lectura. El instructor le da un título a la lectura y pega su texto. Los encabezados, listas, enlaces, tablas y el formato se conservan, y las imágenes se conservan cuando se cargan a través de `https`.

Los estudiantes abren la lectura en el LMS, resaltan cualquier pasaje y discuten ese pasaje en un chat que se abre justo al lado. Todos los miembros del curso ven los pasajes resaltados y pueden unirse a cada discusión. Los estudiantes inician sesión a través del lanzamiento LTI, igual que con los comentarios.

#### Collab Chat + Comments

La misma lectura con discusiones en línea, más una sección de comentarios en hilo debajo para discutir la lectura en su conjunto.

#### Notas sobre las lecturas

- **Cada ubicación tiene sus propias discusiones.** Una lectura copiada a otro curso, o al curso del siguiente período, comienza con discusiones nuevas allí. El texto de la lectura es compartido.
- **Añade una nueva lectura para los cambios.** Los resaltados se anclan al texto exacto de la lectura. Una vez que los estudiantes hayan comenzado a discutirla, añade una nueva lectura para una versión revisada.
- **El contenido pegado se limpia.** Los scripts, estilos, marcos incrustados y cualquier otra cosa que no sea formato de documento simple se eliminan cuando se guarda la lectura. Las lecturas pueden tener hasta unos 500 KB de texto después de la limpieza.
- **Las imágenes se cargan desde su servidor original.** Una imagen pegada en una lectura se carga desde donde esté alojada, sin enviar la dirección de la página del LMS, pero ese servidor sí ve la dirección IP del estudiante.