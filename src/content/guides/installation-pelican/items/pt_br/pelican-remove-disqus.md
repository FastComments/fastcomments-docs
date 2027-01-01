O tema `notmyidea` exibe uma seção de comentários do Disqus nos artigos quando tanto `DISQUS_SITENAME` quanto `SITEURL` estão definidos. Como `SITEURL` geralmente fica vazio durante o desenvolvimento, a seção do Disqus pode estar ausente na visualização local e presente no site publicado.

Para exibir apenas o FastComments, remova a linha `DISQUS_SITENAME` tanto de `pelicanconf.py` quanto de `publishconf.py`, e depois gere o site novamente. Isso também remove o script de contagem de comentários do Disqus do tema e os links de comentários nas listagens de artigos.

O tema `simple` não inclui uma seção de comentários.

Outros temas podem ter suas próprias configurações de comentários. Consulte a documentação do tema para conhecer seus nomes e desative-os para que os artigos não exibam duas seções de comentários.