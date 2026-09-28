## Tela do Elenco
 
### Imagens do Protótipo da Página

> <img width="400" height="500" alt="Image" src="https://github.com/user-attachments/assets/dee483f6-cf66-4e80-9e57-c60e5692c5ba" />
 
### Descrição
Essa página possui a finalidade de mostrar **quais dubladores deram voz aos personagens** do filme na versão original. Cada integrante aparece em um cartão com sua foto, o nome do personagem e o nome de quem o dublou.
 
### Como a tela funciona
1. A tela lê o arquivo `elenco.json` através do `DataLoader.carregarElenco()`.
2. Para cada item da lista, é criado um cartão com a foto, o personagem e o dublador.
3. Se a foto do dublador não existir na pasta `img/elenco/`, o app exibe automaticamente um ícone de pessoa no lugar, sem gerar erro.
### Widgets
- **`AppBar` + `IconButton`:** barra superior e botão de casa para retornar à Visão Geral.
- **`SingleChildScrollView` + `Column`:** rolagem do conteúdo.
- **`Container`:** fundo de cada cartão do elenco, com uma faixa dourada na lateral esquerda.
- **`Row`:** posiciona a foto ao lado dos textos.
- **`ClipRRect` + `Image.asset`:** exibe a foto de forma arredondada.
- **`CircleAvatar`:** ícone de pessoa exibido quando a foto não existe (usado dentro do `errorBuilder` da imagem).
- **`Expanded`:** faz o bloco de textos ocupar o espaço restante ao lado da foto.
- **`FutureBuilder`:** carrega a lista a partir do JSON.
- **`Text`:** nome do personagem e do dublador.
### Classes e JSON
Foi criada a classe **`MembroElenco`**, com os atributos `personagem`, `dublador` e `imagem`. Os dados vêm do arquivo `elenco.json`.
 
#### Estrutura do JSON (`elenco.json`)
```json
[
  {
    "personagem": "<nome do personagem>",
    "dublador": "<nome do dublador>",
    "imagem": "<caminho da imagem>"
  }
]
```