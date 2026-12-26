Когда пользователь оставляет комментарий или голос, не будучи авторизованным, или когда его аккаунт не
подтверждён, он получит письмо с просьбой подтвердить это действие.

Однако мы стараемся не рассылать спам вашим пользователям и не отправляем более одного
письма с подтверждением за сессию. Подробнее см. в разделе Sessions.

По умолчанию письма с подтверждением комментария выглядят следующим образом:

[app-screenshot-start url='/test-e2e/email/commenter-verify-post?comment=%7B"commenterName"%3A"Alexander"%2C"comment"%3A"This%20is%20my%20comment."%2C"commentHTML"%3A"This%20is%20my%20comment."%2C"date"%3A1588812198540%7D&removedInDays=3&removedInDaysCount=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyPostUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Стандартное письмо с подтверждением, цитирующее комментарий Alexander с кнопкой для подтверждения публикации'; title='Письмо с подтверждением комментария' app-screenshot-end]

По умолчанию письма с подтверждением голоса выглядят следующим образом:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.content'; alt='Стандартное письмо с просьбой к Devon подтвердить голос, показывающее прокомментированный материал и кнопку подтверждения'; title='Письмо с подтверждением голоса' app-screenshot-end]

По умолчанию FastComments отображает свой логотип и название в подвале этих писем:

[app-screenshot-start url='/test-e2e/email/commenter-verify-vote?vote=%7B"commenterName"%3A"Devon"%2C"comment"%3A"This%20is%20my%20comment.%20I%20totally%20left%20it%20intentionally.%20Yup."%2C"date"%3A1588812198540%7D&commenterName=Devon&url=some%20-%20url&removedInDays=3&FC_DOMAIN=https%3A%2F%2Ffastcomments.com&tenant=%7B"removeUnverifiedComments"%3Atrue%7D&verifyUrl=http%3A%2F%2Fexample.com&locale=en_us&API_KEY=T0ph%20123!'; linkUrl=false; selector = '.footer'; width = 700; alt='Нижняя часть письма с подтверждением, где в подвале отображаются стандартные логотип и название FastComments'; title='Подвал письма' app-screenshot-end]

Если вы используете тарифы Flex, Pro или Unlimited, [имя отправителя, email и брендинг можно настроить](/guide-multiple-sites.html#from-name-email-logo).