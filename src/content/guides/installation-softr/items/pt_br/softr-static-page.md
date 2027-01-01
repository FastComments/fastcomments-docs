Estas etapas se aplicam a aplicativos Softr Classic.

1. Abra o aplicativo no Softr Studio e vá para a página que deve ter comentários.
2. Adicione um bloco e selecione `Static` e, em seguida, `Custom code`.
3. Abra as configurações do bloco e cole o seguinte código:

[code-example-start config = {}; title = 'Código FastComments para Softr'; code-example-end]

Se você estiver conectado ao FastComments, o snippet acima contém seu tenant ID. Se o tenant ID no snippet for `demo`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

Clique em `Preview` para verificar a página e, em seguida, publique o aplicativo.

O widget identifica o tópico de comentários pela URL da página, portanto o mesmo código pode ser adicionado a várias páginas estáticas e cada página terá seu próprio tópico. Para uma página que contém um bloco Item Details, use o código de [item details](#softr-item-details) em vez disso.