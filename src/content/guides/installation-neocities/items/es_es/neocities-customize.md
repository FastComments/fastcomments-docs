Las opciones de estilo y del widget se describen en la [Documentación de Personalización](/guide-customizations-and-configuration.html).

Las opciones configuradas en código van en el objeto pasado a `window.FastCommentsUI`. Las opciones que no requieren código se pueden configurar en la [Interfaz de Personalización del Widget](https://fastcomments.com/auth/my-account/customize-widget).

## Fondos Oscuros

El widget detecta un fondo de página oscuro y cambia a texto claro. Si la detección no coincide con el diseño del sitio, configure `hasDarkBackground` en el código. Consulte [Soporte para Fondos Oscuros](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizado

El widget se renderiza dentro de un iframe, por lo que los archivos CSS del sitio de Neocities no se le aplican. Añada estilos para el widget en `Custom CSS` en la Interfaz de Personalización del Widget, o páselos con la opción `customCSS`. Consulte [Estilos Personalizados](/guide-customizations-and-configuration.html#custom-css).

Para eliminar los estilos predeterminados del widget y darle estilo desde una base vacía, consulte [Desactivar Todos los Estilos Predeterminados](/guide-customizations-and-configuration.html#no-styles).