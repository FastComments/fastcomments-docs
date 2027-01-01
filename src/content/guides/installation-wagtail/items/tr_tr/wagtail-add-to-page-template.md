Wagtail, her sayfa türünü sayfa modelinin adını taşıyan bir şablonla render eder. `blog` adlı bir uygulamadaki `BlogPage` modeli, model farklı bir `template` tanımlamadıkça `blog/templates/blog/blog_page.html` dosyasını kullanır.

Yorumların görünmesi gereken sayfa türünün şablonunu açın ve yorumların görünmesini istediğiniz yere yorumlar şablonunu ekleyin:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

Bu şablonun geri kalanı bir örnektir. Kendi işaretlemenizi koruyun ve yalnızca `{% include %}` satırını ekleyin. Bu satır bir `{% block %}` içinde olmalıdır, çünkü Django, başka bir şablonu genişleten bir şablonda blok dışında kalan içeriği çıktı olarak vermez.

Yorumların görünmesi gereken her sayfa türü için bu adımı tekrarlayın. Şablonu her sayfa için bir kez ekleyin.

Dahil edilen şablon, sayfa şablonundan `page` ve `request` değişkenlerini okur. Wagtail, `page` değişkenini her sayfa şablonunda sağlar. `request` değişkeni, `wagtail start` ile oluşturulan projelerde etkinleştirilmiş olan `django.template.context_processors.request` bağlam işlemcisini gerektirir.

Şablon değişikliklerini dağıtın ve yayınlanmış bir sayfa açın. Yorum bileşeni, şablonun dahil edildiği yerde görünür.