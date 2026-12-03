### GitHub'dan Kurulum

Doğrudan bir release etiketinden kurulum yapın (önerilir, tamamen tekrarlanabilir):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Bir dal yerine etiketi sabitleyin, böylece derlemeler deterministik olur. Aynı form `requirements.txt` içinde de çalışır:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Etiketlenmiş her [GitHub Release](https://github.com/FastComments/fastcomments-python/releases), doğrudan bir ikili artefakt kurmayı tercih ederseniz, eklenmiş derlenmiş bir wheel dosyasına da sahiptir.

### Kütüphane İçeriği

Bu kütüphane iki modül içerir: oluşturulmuş API istemcisi ve API ile çalışmayı kolaylaştıran, SSO desteği de dahil olmak üzere elle yazılmış yardımcı araçlar içeren çekirdek Python kütüphanesi.

- [API İstemci Kütüphanesi Dokümantasyonu](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [SSO Örnekleri Dahil Çekirdek Kütüphane Dokümantasyonu](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Herkese Açık ve Güvenli API'ler

API istemcisi için üç sınıf vardır: `DefaultApi`, `PublicApi` ve `ModerationApi`. `DefaultApi`, API anahtarınızı gerektiren metotları içerir; `PublicApi`, kimlik doğrulama olmadan doğrudan bir tarayıcıdan/mobil cihazdan vb. yapılabilecek metotları içerir. `ModerationApi`, canlı ve hızlı moderasyon için kapsamlı bir API seti sunar. Her `ModerationApi` metodu bir `sso` parametresi kabul eder ve SSO veya bir FastComments.com oturum çerezi aracılığıyla kimlik doğrulaması yapabilir.