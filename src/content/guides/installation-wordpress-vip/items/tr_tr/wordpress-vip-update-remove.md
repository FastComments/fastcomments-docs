#### Güncelleme

Eklenti, deposundaki dizininin değiştirilmesiyle güncellenir. Yeni bir branch'te:

[inline-code-attrs-start title = 'FastComments Eklentisini Güncelle'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Branch'i push edin ve ilk kurulumda olduğu gibi pull request açın. Eklenti, deployment sonrası ilk WordPress isteğinde yeni sürümü algılar ve gerekirse veritabanı tablolarını günceller. FastComments bağlantısı ve eklenti ayarları korunur.

VIP Dashboard'un `Plugins` paneli, dağıtılmış eklentiler için mevcut güncellemeleri listeler ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Kaldırma

Eklentiyi devre dışı bırakmak, bağlantı token'ını WordPress veritabanından kaldırır ve senkronizasyon olayının zamanlamasını iptal eder. Bu kod yalnızca eklenti `Plugins` ekranında devre dışı bırakıldığında çalışır. `plugin-loader.php` dosyasından satırı kaldırmak bu kodu çalıştırmaz ve token ile zamanlanmış olay veritabanında kalır.

Kod içinde etkinleştirilmiş bir eklentiyi kaldırmak için:

1. `/client-mu-plugins/plugin-loader.php` dosyasından `wpcom_vip_load_plugin()` satırını kaldırın ve deploy edin. `plugins/fastcomments` dizinini koruyun.
2. `Plugins` ekranında, eklenti etkin değilse FastComments altındaki `Activate` düğmesine tıklayın ve ardından `Deactivate` düğmesine tıklayın.
3. `plugins/fastcomments` dizinini depodan silin ve deploy edin.

WordPress'e senkronize edilmiş yorumlar WordPress veritabanında kalır ve temanın yorum bölümü yeniden gösterilir. FastComments hesabınızdaki yorumlar silinmez. Önce son yorumları WordPress'e kopyalamak için, eklentiyi kaldırmadan önce `Manually Sync` işlemini çalıştırın.