## Visão Geral do Aplicativo
 
### Objetivo
O objetivo do aplicativo é apresentar o filme Mulan de forma organizada e visualmente atrativa, dividindo as informações em páginas temáticas, de modo que o usuário encontre rapidamente o que procura.
 
### Características principais
- **Telas estáticas:** todas as telas são `StatelessWidget`, ou seja, não possuem estado interno que muda com a interação do usuário. O conteúdo é apenas exibido.
- **Abertura direta:** o app não possui uma tela de início separada; ele abre diretamente na **Visão Geral**.
- **Navegação por rodapé:** as cinco páginas principais são acessadas por um rodapé fixo, como nos apps de streaming.
- **Dados em JSON:** todos os textos e listas ficam em arquivos JSON, separados do código.
- **Imagens locais:** as imagens ficam na pasta `img/` dentro do projeto, sem depender da internet.
- **Tolerância a imagens ausentes:** caso alguma imagem ainda não tenha sido adicionada, o app não quebra: exibe um ícone no lugar.