Bu kılavuzdaki kod parçacıkları FastComments'i Softr kullanıcı hesaplarına bağlamaz. Softr uygulamasına giriş yapmış ziyaretçiler FastComments'e otomatik olarak giriş yapmış olmaz.

Softr, özel kod için `window.logged_in_user` nesnesini, `softr_user_email` ve `softr_user_full_name` özellikleriyle birlikte belgeler. Bu değerler tarayıcıda okunur ve ziyaretçinin kimliğinin kanıtı değildir.

Kullanıcı hesaplarını güvenli bir şekilde bağlamak, bir sunucuda imzalanan bir yük ile tek oturum açma (SSO) gerektirir. Bkz. [SSO Dokümantasyonu](/guide-customizations-and-configuration.html#sso).

FastComments API gizli anahtarını bir Custom Code bloğuna koymayın. Bloktaki kod, sayfayı ziyaret eden her ziyaretçinin tarayıcısına gönderilir.