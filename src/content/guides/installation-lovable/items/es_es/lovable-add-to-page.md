La página que muestra el registro debe importar el componente y pasarle los valores del registro. En este ejemplo, la página ha cargado una entrada de blog en una variable llamada `post`:

[inline-code-attrs-start title = 'Comentarios en una página de entrada de blog'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

El nombre de la variable, los nombres de los campos y la ruta dependen de tu proyecto. Si el proyecto no define el alias de importación `@`, usa una ruta relativa al componente.

#### Valores

- `urlId` identifica el hilo de comentarios. Usa un valor que no cambie, como el ID de base de datos del registro. Si se usa el slug en su lugar, cambiar el slug inicia un nuevo hilo. Consulta [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` se usa en los correos de notificación y en los enlaces de moderación. Usa la dirección de la aplicación publicada, para que los enlaces en los correos no apunten a la vista previa de Lovable.
- `pageTitle` se almacena junto con el hilo para su uso en las herramientas de moderación.

En una página que no muestra un registro, usa un valor fijo para `urlId`, como `urlId="about"`. Cada página que deba tener su propio hilo necesita un valor diferente.

Cuando un visitante pasa de una entrada a otra sin una recarga completa de la página, la prop `urlId` cambia y el widget carga el hilo de la nueva entrada. Esto requiere `fastcomments-react` 4.1.4 o posterior. Para actualizar una versión anterior, pide a Lovable en el chat del proyecto que actualice `fastcomments-react` a la última versión.

La vista previa y la aplicación publicada usan los mismos valores de `urlId`, por lo que los comentarios publicados en la vista previa también aparecen en la aplicación publicada.