Un agente de programación como Claude Code, Cursor o un asistente basado en MCP puede configurar FastComments por ti sin que tengas que rellenar el formulario de registro. Esto es útil cuando le pides a un agente que "añada comentarios a mi sitio" y aún no tienes una cuenta.

### Cómo funciona

1. El agente crea una nueva cuenta y recibe una clave de API y un enlace de reclamación. La clave de API funciona de inmediato, por lo que el agente puede configurar la cuenta e instalar el widget en tu sitio.
2. El agente te entrega el enlace de reclamación. Ábrelo en tu navegador, inicia sesión o crea un inicio de sesión, y confirma la reclamación. La cuenta pasa a ser tuya: la gestionas tú, junto con su facturación y sus claves de API, desde el panel de control. La página muestra la clave de API que posee el agente para que puedas revocarla si ya no quieres que el agente, o quien lo opere, tenga acceso.
3. Si nadie abre el enlace de reclamación en un plazo de 72 horas, la cuenta y su clave se eliminan. Pide al agente que cree una nueva.

Hasta que sea reclamada, la cuenta tiene los mismos límites que una prueba gratuita normal, excepto en los créditos de API: recibe 5.000 al mes.

### Si ya tienes una cuenta

Cada inicio de sesión posee una cuenta. Si abres un enlace de reclamación mientras tienes la sesión iniciada en una cuenta existente, la página te permite elegir:

- **Adjuntar a mi cuenta** convierte la nueva cuenta en un tenant gestionado por la cuenta con la que has iniciado sesión. Esto requiere un plan de pago con white labeling, y el uso del nuevo tenant se factura a tu cuenta.
- **Cerrar sesión y reclamar con otro inicio de sesión** cierra tu sesión y te devuelve a la página de reclamación para que puedas reclamarla con un inicio de sesión diferente.

### Para autores de agentes

Las instrucciones para agentes en [fastcomments.com/agents.md](https://fastcomments.com/agents.md) describen la llamada de creación de cuenta, los campos de la respuesta y cómo entregar el enlace de reclamación a la persona para la que trabajas. La llamada no necesita clave de API y tiene un límite de peticiones por dirección IP.