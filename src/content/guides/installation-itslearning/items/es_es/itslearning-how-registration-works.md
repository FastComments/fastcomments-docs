itslearning está certificada por 1EdTech como plataforma LTI Advantage Complete. La certificación cubre LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 y Assignment and Grade Services 2.0. Consulte el [listado de certificación de 1EdTech para itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning no documenta LTI Dynamic Registration, por lo que la URL de registro generada en la <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">página de configuración de LTI 1.3</a> de FastComments no se utiliza para itslearning. La conexión se configura manualmente intercambiando valores de configuración:

1. Usted solicita el registro al soporte de itslearning y les proporciona los endpoints de FastComments.
2. itslearning devuelve un Client ID, un Deployment ID y los endpoints de su plataforma.
3. El soporte de FastComments registra esos valores en su cuenta de FastComments.
4. Un administrador del sistema añade la aplicación FastComments en **Administration** > **Manage apps**.
5. Los profesores añaden FastComments a los planes de curso.

Cada elemento de FastComments en un curso tiene su propio hilo de comentarios, identificado por el LTI resource link ID.