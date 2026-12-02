itslearning е сертифициран от 1EdTech като LTI Advantage Complete платформа. Сертификацията обхваща LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 и Assignment and Grade Services 2.0. Вижте [списъка с сертификации на 1EdTech за itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning не документира LTI Dynamic Registration, така че URL адресът за регистрация, генериран на страницата за конфигурация <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 Configuration</a> на FastComments, не се използва за itslearning. Връзката се настройва ръчно чрез обмен на конфигурационни стойности:

1. Вие заявявате регистрацията от поддръжката на itslearning и им предоставяте крайните точки (endpoints) на FastComments.
2. itslearning връща Client ID, Deployment ID и своите платформени крайни точки.
3. Поддръжката на FastComments регистрира тези стойности във вашия FastComments акаунт.
4. Системен администратор добавя приложението FastComments под **Administration** > **Manage apps**.
5. Учителите добавят FastComments към плановете на курсовете.

Всеки елемент на FastComments в курс получава собствена нишка с коментари, свързана с LTI resource link ID.