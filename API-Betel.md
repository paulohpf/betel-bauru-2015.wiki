### API BETEL
O Arquivo 'api_betel.js' que se encontra em 'twentytwelve-chield/api_betel.js' contém funções escritas para facilitar a manipulação de objetos dentro do site.

`mostraCampo(id)`: Quando passado o `id` do objeto, o parâmetro `display` será alterado para `block`, exibindo o campo ocultado.

`escondeCampo(id)`: Quando passado o `id` do objeto, o parâmetro `display` será alterado para `none`, ocultando o campo exibido.

`valor(id, valor)`: Quando passado somente o `id` do objeto, será capturado o que estiver escrito no campo Input e quando passado junto o `valor` o campo será alterado.

`valor_div(id, valor)`: Quando passado somente o `id` do objeto, será capturado o código escrito dentro da `<div>código</div>` e quando passado junto o `valor` o código será alterado.

`focus(id)`: A janela será levada ao objeto passado em `id` e se for campo `<input>` se tornará foco para edição automaticamente. 

`mudarClass(id, valor)`: Quando passado somente o `id` será retornado a class em CSS e quando passado junto o `valor` ele será alterado.

`alerta(texto)`: Exibe uma caixa de alerta para o usuário com o `texto `passado por referencia.