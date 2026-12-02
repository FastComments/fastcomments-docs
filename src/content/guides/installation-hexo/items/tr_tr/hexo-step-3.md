Betikler, Hexo başladığında yüklenir. `hexo server` zaten çalışıyorsa, `scripts/fastcomments.js` dosyasını yüklemesi için durdurun ve yeniden başlatın:

[inline-code-attrs-start title = 'Yerel Sunucuyu Başlatın'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

`http://localhost:4000/` adresinde bir yazı açarak yorum bileşeninin yazı içeriğinin altında göründüğünü kontrol edin.

Bileşen beklendiği gibi göründüğünde, siteyi her zamanki iş akışınızla oluşturun ve dağıtın, örneğin:

[inline-code-attrs-start title = 'Oluştur ve Dağıt'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean`, önbellek dosyasını ve daha önce oluşturulmuş dosyaları kaldırır, böylece tüm yazılar yeni betikle yeniden oluşturulur.