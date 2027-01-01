Die Codeausschnitte in dieser Anleitung verbinden FastComments nicht mit Softr-Benutzerkonten. Besucher, die in der Softr-App angemeldet sind, sind nicht automatisch bei FastComments angemeldet.

Softr dokumentiert ein `window.logged_in_user`-Objekt für benutzerdefinierten Code, mit den Eigenschaften `softr_user_email` und `softr_user_full_name`. Diese Werte werden im Browser ausgelesen und sind kein Beweis für die Identität des Besuchers.

Eine sichere Verbindung von Benutzerkonten erfordert Single Sign-On (SSO) mit einer Payload, die auf einem Server signiert wird. Siehe die [SSO-Dokumentation](/guide-customizations-and-configuration.html#sso).

Legen Sie kein FastComments-API-Geheimnis in einen Custom-Code-Block. Der Code in diesem Block wird an den Browser jedes Besuchers der Seite gesendet.