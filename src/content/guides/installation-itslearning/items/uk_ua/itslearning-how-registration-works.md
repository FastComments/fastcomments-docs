itslearning сертифікована 1EdTech як платформа LTI Advantage Complete. Сертифікація охоплює LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0 та Assignment and Grade Services 2.0. Дивіться [список сертифікацій 1EdTech для itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning не документує LTI Dynamic Registration, тому URL реєстрації, згенерований на <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">сторінці налаштування LTI 1.3</a> FastComments, не використовується для itslearning. З'єднання налаштовується вручну шляхом обміну конфігураційними значеннями:

1. Ви запитуєте реєстрацію в службі підтримки itslearning і надаєте їм кінцеві точки FastComments.
2. itslearning повертає Client ID, Deployment ID та кінцеві точки своєї платформи.
3. Служба підтримки FastComments реєструє ці значення у вашому обліковому записі FastComments.
4. Системний адміністратор додає застосунок FastComments у розділі **Administration** > **Manage apps**.
5. Вчителі додають FastComments до планів курсів.

Кожен елемент FastComments у курсі отримує власну гілку коментарів, прив'язану до LTI resource link ID.