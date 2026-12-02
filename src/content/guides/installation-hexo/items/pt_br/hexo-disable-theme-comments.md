Muitos temas do Hexo incluem configurações para sistemas de comentários de terceiros. Se o seu tema já renderiza uma seção de comentários, desative-a na configuração do tema para que os posts não exibam duas seções de comentários.

O tema padrão, `landscape`, renderiza uma seção de comentários nos posts quando `disqus_shortname` está definido, ou quando `valine.enable` é `true` e o `appId` e o `appKey` do Valine estão definidos. Para desativar esses recursos, remova o valor de `disqus_shortname` e defina `valine.enable` como `false` na configuração do tema (`_config.landscape.yml` na raiz do site, ou o `_config.yml` do próprio tema).

Para outros temas, consulte a documentação do tema para saber o nome de suas configurações de comentários.