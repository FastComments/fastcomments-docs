Una herramienta LTI 1.3 que aún no está en la App library de itslearning debe ser registrada por itslearning. La documentación para desarrolladores de itslearning describe dos caminos:

- Registro en la App library. itslearning añade una herramienta a su App library global cuando un cliente mutuo lo solicita. La solicitud se realiza a través de su oficina local de itslearning.
- Registro solo para el sitio. La posibilidad de registrar su propia aplicación solo para su propio sitio puede ser habilitada por su soporte local de itslearning.

Contacte a su contacto de soporte de itslearning, solicite uno de estos caminos para FastComments y proporcione los valores que se indican a continuación.

#### Configuración de la herramienta FastComments

itslearning solicita al proveedor de la herramienta estos valores:

| Campo de itslearning | Valor de FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Nivel de privacidad

El nivel de privacidad de itslearning para una herramienta es por defecto Anonymous. Solicite un nivel de privacidad que envíe el nombre y el correo electrónico del usuario. FastComments utiliza el nombre como nombre visible del comentarista y el correo electrónico para las notificaciones. Cuando no se envía ningún nombre, los comentaristas se muestran como "LMS User".

#### Deployment ID

itslearning puede generar un Deployment ID para cada sitio de cliente o usar un Deployment ID global para la herramienta. Solicite un Deployment ID para su sitio.

#### Valores que itslearning devuelve

Después del registro, itslearning proporciona:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Guarde estos valores para el siguiente paso.