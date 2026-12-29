Las opciones de estilo y del widget se describen en la [Documentación de Personalización](/guide-customizations-and-configuration.html).

Las opciones configuradas en código van en el objeto dentro de `window.fcConfigs` en el Smart Snippet, junto a `tenantId`. Las opciones que no requieren código se pueden configurar en la [Interfaz de Personalización del Widget](https://fastcomments.com/auth/my-account/customize-widget), sin editar el snippet.

## Fondos Oscuros

El widget detecta un fondo de página oscuro y cambia a texto claro. Si la detección no coincide con el diseño del blog, configure `hasDarkBackground` en el código. Consulte [Soporte de Fondos Oscuros](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizado

El widget se renderiza dentro de un iframe, por lo que la configuración de diseño del blog en DropInBlog y el CSS de su sitio web no se aplican a él. Añada estilos para el widget en `Custom CSS` en la Interfaz de Personalización del Widget, o páselos con la opción `customCSS`. Consulte [Estilos Personalizados](/guide-customizations-and-configuration.html#custom-css).