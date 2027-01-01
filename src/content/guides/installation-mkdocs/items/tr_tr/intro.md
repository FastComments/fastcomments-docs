Bu kılavuz, MkDocs ile oluşturulmuş bir dokümantasyon sitesine FastComments canlı yorum widget'ını ekler.

MkDocs bir yorum sistemi içermez. Widget, projenizdeki bir klasörden tek tek tema şablonlarını geçersiz kılan `theme.custom_dir` ayarı ile eklenir. Yüklü tema düzenlenmez.

Talimatlar, `mkdocs.yml` içinde ayarlanan temaya bağlıdır:

- Material for MkDocs için (`name: material`), [Adım 1: Overrides Klasörünü Yapılandırın](#mkdocs-material-step-1) ile başlayın.
- MkDocs ile birlikte gelen temalar için (`name: mkdocs` ve `name: readthedocs`), bkz. [mkdocs ve readthedocs Temalarına Yorum Ekleme](#mkdocs-built-in-themes).

Material for MkDocs'un geliştiricileri, temanın 5 Mayıs 2027'de kullanım ömrünün sona ereceğini duyurdu ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Bu kılavuzdaki adımlar 9. sürüm için geçerlidir.

Bu kılavuz bir FastComments hesabı gerektirir. [Buradan bir hesap oluşturabilirsiniz.](https://fastcomments.com/auth/tenant-signup?packageId=flex)