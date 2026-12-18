La forma más sencilla de añadir FastComments a Framer es el componente de código de FastComments. No requiere código y se ajusta al tamaño del hilo de comentarios, por lo que no hay alturas fijas que gestionar.

1. Abre [FastComments en el Marketplace de Framer](https://www.framer.com/marketplace/components/fastcomments/) y añádelo a tu proyecto.
2. Coloca el componente en una página. Para que cada entrada de blog u otro elemento del CMS tenga su propio hilo, colócalo en la plantilla de página de la colección del CMS en su lugar.
3. Con el componente seleccionado, configura **Tenant ID** en el panel de propiedades de la derecha. Puedes encontrar tu Tenant ID en [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Añade el dominio de tu sitio a tu cuenta de FastComments](https://fastcomments.com/auth/my-account/configure-domains), incluyendo tu dominio `framer.website` o `framer.app` si usas uno, y luego publica tu sitio.

<div class="screenshot white-bg">
    <div class="title">Propiedades del componente FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Propiedades del componente FastComments" />
</div>

El lienzo de Framer muestra un marcador de posición para el componente. El widget en vivo funciona en Vista previa y en tu sitio publicado.

El código fuente del componente está en [GitHub](https://github.com/FastComments/fastcomments-framer) si prefieres pegarlo manualmente en un nuevo archivo de código.