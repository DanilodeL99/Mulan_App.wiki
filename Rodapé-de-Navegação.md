## Rodapé de Navegação
 
### Descrição
As cinco páginas principais (**Visão Geral, Enredo, Elenco, Curiosidades e Estatísticas**) compartilham um **rodapé fixo**, no estilo dos aplicativos de streaming. Ele permite alternar entre as páginas com um único toque, sem precisar voltar para a tela anterior.
 
### Como funciona
- Cada opção do rodapé possui um ícone e um nome.
- A opção da página em que o usuário está recebe **destaque dourado** e um pequeno traço no topo.
- Ao tocar em outra opção, o app troca de página com `Navigator.pushReplacement`, que **substitui** a tela atual em vez de empilhar uma nova. Assim, o botão de voltar não fica cheio de telas acumuladas.
### Widgets
- **`Row`:** divide o rodapé em cinco partes iguais.
- **`Expanded`:** faz cada opção ocupar o mesmo espaço.
- **`InkWell`:** detecta o clique do usuário em cada opção.
- **`Column`:** organiza o traço, o ícone e o nome de cada opção.
- **`Icon` e `Text`:** ícone e nome de cada opção.
- **`SafeArea`:** evita que o rodapé fique atrás da barra de gestos dos celulares.
### Por que não usar estado?
Uma abordagem comum seria guardar em uma variável qual aba está selecionada (o que exigiria um `StatefulWidget`). Aqui, como cada aba é uma tela própria que informa ao rodapé qual é o seu índice, todas as telas continuam sendo **`StatelessWidget`**, mantendo a proposta do projeto.