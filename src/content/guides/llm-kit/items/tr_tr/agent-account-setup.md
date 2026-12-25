Claude Code, Cursor veya MCP tabanlı bir asistan gibi bir kodlama ajanı, kayıt formunu doldurmanıza gerek kalmadan FastComments'u sizin için kurabilir. Bu, bir ajana "siteme yorum ekle" dediğinizde ve henüz bir hesabınız olmadığında kullanışlıdır.

### Nasıl çalışır

1. Ajan yeni bir hesap oluşturur ve bir API anahtarı ile bir talep bağlantısı alır. API anahtarı hemen çalışır, böylece ajan hesabı yapılandırabilir ve widget'ı sitenize kurabilir.
2. Ajan size talep bağlantısını verir. Tarayıcınızda açın, giriş yapın veya bir giriş oluşturun ve talebi onaylayın. Hesap bundan sonra sizin olur: onu, faturalandırmasını ve API anahtarlarını panelden yönetirsiniz. Sayfa, ajanın elinde tuttuğu API anahtarını listeler, böylece artık ajanın (veya onu çalıştıran kişinin) erişimini istemiyorsanız anahtarı iptal edebilirsiniz.
3. 72 saat içinde kimse talep bağlantısını açmazsa, hesap ve anahtarı silinir. Ajandan yeni bir tane oluşturmasını isteyin.

Talep edilene kadar, hesap normal ücretsiz deneme ile aynı sınırlamalara sahiptir; API kredileri hariç: ayda 5.000 kredi alır.

### Zaten bir hesabınız varsa

Her giriş tek bir hesaba sahiptir. Mevcut bir hesaba giriş yapmışken bir talep bağlantısı açarsanız, sayfa size şunları seçme imkanı sunar:

- **Hesabıma ekle**, yeni hesabı giriş yaptığınız hesabın yönetilen bir kiracısı (tenant) yapar. Bu, beyaz etiketli (white labeling) ücretli bir plan gerektirir ve yeni kiracının kullanımı hesabınıza faturalandırılır.
- **Çıkış yap ve başka bir giriş ile talep et**, sizi oturumdan çıkarır ve talep sayfasına geri götürür, böylece farklı bir giriş ile talep edebilirsiniz.

### Ajan yazarları için

[fastcomments.com/agents.md](https://fastcomments.com/agents.md) adresindeki ajan talimatları, hesap oluşturma çağrısını, yanıttaki alanları ve talep bağlantısını çalıştığınız kişiye nasıl teslim edeceğinizi açıklar. Çağrı API anahtarı gerektirmez ve IP adresi başına hız sınırına tabidir.