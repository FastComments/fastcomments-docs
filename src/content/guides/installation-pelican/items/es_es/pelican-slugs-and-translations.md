La plantilla usa el slug del artículo como el [urlId](/guide-customizations-and-configuration.html#url-id) de su hilo de comentarios. El hilo permanece asociado al artículo cuando cambia su fecha o categoría, o cuando cambias la configuración de `ARTICLE_URL`.

#### Cambiar un Slug

Por defecto, Pelican genera el slug a partir del título cuando un artículo no define uno. Cambiar el título cambia entonces el slug, y el artículo carga un hilo nuevo y vacío. Establece el campo `Slug` en los metadatos del artículo para mantener el slug fijo:

[inline-code-attrs-start title = 'Artículo con un Slug Fijo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Los comentarios publicados bajo un slug anterior se conservan bajo ese slug.

#### Artículos Traducidos

Pelican trata los artículos con el mismo slug y diferentes valores de `lang` como traducciones entre sí. Como las traducciones comparten el slug, todas las versiones de idioma de un artículo muestran el mismo hilo de comentarios.

Para dar a cada idioma su propio hilo, reemplaza la línea `urlId` en `theme_overrides/article.html` con lo siguiente:

[inline-code-attrs-start title = 'Un Hilo por Idioma'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Toma esta decisión antes de que el sitio reciba comentarios. Cambiar el formato de `urlId` más tarde desconecta los artículos de sus hilos existentes.

Si estableces `ARTICLE_TRANSLATION_ID` en un campo distinto de `slug`, las traducciones pueden tener slugs diferentes, y cada slug tiene su propio hilo.