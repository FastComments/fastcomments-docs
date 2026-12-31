El Smart Snippet funciona en sitios que añaden DropInBlog con su incrustación JS, el `Blog Script` y el `Blog Container` de `Code & Layout` en DropInBlog. Es el método recomendado, porque DropInBlog coloca la sección de comentarios directamente después del contenido de la entrada.

Un sitio que usa la incrustación JS puede, en su lugar, añadir el código de FastComments a su propia página, junto al código de DropInBlog. Use esto cuando la sección de comentarios deba colocarse fuera del contenedor del blog, por ejemplo en una parte del diseño de la página que DropInBlog no renderiza. No use ambos métodos, o la sección de comentarios se añadirá dos veces.

DropInBlog muestra la lista de entradas y cada entrada en la misma página, y abre una entrada añadiendo `?p=` y el slug de la entrada a la dirección. El siguiente código solo carga la sección de comentarios cuando la dirección contiene `?p=`, por lo que la lista de entradas y las páginas de categorías no muestran una. Si el blog usa el SEO Supercharger de DropInBlog para URLs de entradas limpias, las direcciones no contienen `?p=`, así que use el Smart Snippet en su lugar.

Pegue el código en el HTML de la página del blog, directamente después del `Blog Container`:

[inline-code-attrs-start title = 'Incrustación JS de DropInBlog con FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

La primera línea es el `Blog Container` que ya está en la página. Mantenga el `Blog Script` de DropInBlog donde está.

Con este método, la sección de comentarios aparece debajo de todo lo que DropInBlog renderiza para la entrada, incluido el enlace `Back to Blog` y las entradas relacionadas. Para mostrarla directamente después del contenido de la entrada, use el Smart Snippet.