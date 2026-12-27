Configurar la autenticación SAML en FastComments requiere tanto la configuración en tu panel de administración como la configuración en tu proveedor de identidad.

### Requisitos previos

Antes de configurar SAML, asegúrate de tener:

- El plan Unlimited de FastComments o un plan empresarial personalizado. Los planes Creators, Flex y Pro no incluyen SAML, excepto algunas cuentas antiguas de Flex y Pro que ya lo tienen.
- Acceso administrativo a tu cuenta de FastComments
- Acceso administrativo a tu proveedor de identidad
- Los metadatos SAML de tu IdP o la información del certificado

### Acceso a la configuración SAML

1. Inicia sesión en tu [panel de administración de FastComments](https://fastcomments.com/auth/my-account)
2. Navega a **API/SSO Settings** en la barra lateral izquierda
3. Haz clic en el botón **SAML Config**

Si no ves el botón SAML Config, verifica que:
- El paquete de tu cuenta incluya SAML (Unlimited o un plan empresarial personalizado)
- Tengas permisos administrativos
- Tu usuario tenga los roles API Admin o Admin Admin

### Configuración básica de SAML

#### Habilitar la autenticación SAML

1. Marca la casilla **Enable SAML Authentication**
2. Esto activa SAML para tu tenant y hace que los campos de configuración estén disponibles

#### Campos obligatorios

**IdP Single Sign-On URL** *(Obligatorio)*
- La URL a la que se redirigirá a los usuarios para la autenticación
- Normalmente la proporciona tu proveedor de identidad
- Ejemplo: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Obligatorio)*
- El certificado público de tu proveedor de identidad
- Se utiliza para verificar la autenticidad de las respuestas SAML
- Debe incluir el certificado completo con los marcadores BEGIN/END
- Formato de ejemplo:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Campos opcionales

**IdP Entity ID / Issuer**
- Identifica a tu proveedor de identidad
- Si se deja en blanco, se usa por defecto tu URL de FastComments
- Debe coincidir con el emisor configurado en tu IdP

### Configuración avanzada

#### Configuración de seguridad

**Signature Algorithm**
- Por defecto es SHA-256 (recomendado)
- Opciones: SHA-1, SHA-256, SHA-512
- Debe coincidir con la configuración de tu IdP

**Digest Algorithm**
- Por defecto es SHA-256 (recomendado)
- Se utiliza para el cálculo del digest en las respuestas SAML
- Debe coincidir con la configuración de tu IdP

**Name ID Format**
- Por defecto es el formato Email Address
- Determina cómo se formatean los identificadores de usuario
- Opciones comunes: Email Address, Persistent, Transient

#### Cifrado (Opcional)

**Private Key for Decryption**
- Solo es necesaria si tu IdP cifra las aserciones SAML
- Pega tu clave privada utilizada para el descifrado
- La mayoría de las implementaciones no requieren el cifrado de aserciones

### Guardar la configuración

1. Revisa todos los ajustes para verificar su exactitud
2. Haz clic en **Save SAML Configuration**
3. El sistema validará tu configuración
4. Si tiene éxito, verás un mensaje de confirmación

### Próximos pasos

Después de guardar tu configuración SAML de FastComments:

1. Configura tu proveedor de identidad utilizando la información del Service Provider
2. Prueba el flujo de autenticación
3. Configura los roles y permisos de usuario según sea necesario

La información del Service Provider necesaria para la configuración de tu IdP se mostrará una vez que SAML esté habilitado.