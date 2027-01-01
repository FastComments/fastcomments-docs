El código establece `urlId`, que identifica el hilo de comentarios, con la ruta del artículo. Por ejemplo, el artículo en `https://docs.example.com/docs/set-up-billing` tiene el `urlId` `/docs/set-up-billing`. Los parámetros de consulta, el hash de la URL y el dominio no forman parte del valor.

- Cambiar el slug de un artículo cambia su ruta, y el artículo muestra entonces un hilo nuevo y vacío. Una regla de redirección en Document360 no mueve los comentarios. Cambiar solo el título no cambia el slug.
- Un artículo en el idioma predeterminado puede estar disponible tanto con como sin el código de idioma en su URL, como `/docs/en/set-up-billing` y `/docs/set-up-billing`. El código elimina el código de idioma predeterminado de la ruta para que ambas URLs muestren el mismo hilo.
- Las traducciones en otros idiomas mantienen su código de idioma en la ruta, por lo que cada traducción tiene su propio hilo.

Cambiar `DEFAULT_LANGUAGE` después de que se hayan dejado comentarios cambia el `urlId` de algunos artículos, que entonces muestran un hilo diferente.

Consulte la [documentación de urlId](/guide-customizations-and-configuration.html#url-id) para obtener más información.