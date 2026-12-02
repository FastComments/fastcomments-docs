Para permitir que los editores activen o desactiven los comentarios en entradas individuales, añade un campo Boolean al tipo de contenido y compruébalo en el frontend antes de renderizar el widget.

#### Añadir el Campo al Modelo de Contenido

1. En la aplicación web de Contentful, ve a la pestaña Content model y abre el tipo de contenido, por ejemplo Blog Post.
2. Haz clic en Add field y selecciona Boolean.
3. Introduce `Comments Enabled` como nombre y comprueba que el ID del campo sea `commentsEnabled`.
4. Haz clic en Add and configure. Opcionalmente, establece un valor por defecto en la pestaña Default value. Contentful aplica los valores por defecto a las entradas cuando se crean.
5. Haz clic en Confirm y, a continuación, en Save para guardar el tipo de contenido.

#### Comprobar el Campo en el Frontend

La siguiente versión de la página de Next.js renderiza el widget a menos que el campo `commentsEnabled` de la entrada sea `false`. Las entradas que se crearon antes de que existiera el campo, y que no tienen valor para él, muestran los comentarios.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento de código anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` por tu ID de tenant.

Para mostrar los comentarios solo en las entradas donde un editor haya establecido el campo en `true`, usa `post.fields.commentsEnabled === true` en su lugar.

Ocultar el widget no elimina los comentarios de la entrada. Cuando el campo se vuelve a cambiar, el hilo existente se muestra de nuevo porque sigue almacenado bajo el ID de la entrada.

Para permitir la lectura de los comentarios existentes mientras se impiden los nuevos, mantén el widget y pasa `readonly={true}` al componente en lugar de ocultarlo. Consulta [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).