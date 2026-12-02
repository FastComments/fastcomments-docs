itslearning сертифицирована 1EdTech как платформа LTI Advantage Complete. Сертификация охватывает LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 и Assignment and Grade Services 2.0. См. [список сертификаций 1EdTech для itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning не документирует LTI Dynamic Registration, поэтому URL регистрации, сгенерированный на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">странице конфигурации LTI 1.3</a> FastComments, не используется для itslearning. Подключение настраивается вручную путём обмена значениями конфигурации:

1. Вы запрашиваете регистрацию в службе поддержки itslearning и предоставляете им конечные точки FastComments.
2. itslearning возвращает Client ID, Deployment ID и конечные точки своей платформы.
3. Служба поддержки FastComments регистрирует эти значения в вашей учётной записи FastComments.
4. Системный администратор добавляет приложение FastComments в разделе **Administration** > **Manage apps**.
5. Преподаватели добавляют FastComments в планы курсов.

Каждый элемент FastComments в курсе получает собственную ветку комментариев, привязанную к LTI resource link ID.