## Tela de Curiosidades
 
### Imagens do Protótipo da Página

> <img width="350" height="500" alt="Image" src="https://github.com/user-attachments/assets/fa59ef5a-e230-4d61-a3e5-4124916bf31c" />
 
### Descrição
Essa página possui a finalidade de apresentar **curiosidades sobre o filme Mulan**, envolvendo tanto os bastidores da produção quanto fatos sobre o próprio filme. Cada curiosidade aparece em uma caixa com um ícone de lâmpada, formando uma lista fácil de ler.
 
### Como a tela funciona
1. A tela lê o arquivo `curiosidades.json` através do `DataLoader.carregarCuriosidades()`.
2. Cada texto da lista vira uma caixa na tela, na mesma ordem em que aparece no JSON.
3. Para adicionar uma nova curiosidade, basta acrescentar um novo item no arquivo JSON, sem alterar o código.
### Widgets
- **`AppBar` + `IconButton`:** barra superior e botão de casa.
- **`SingleChildScrollView` + `Column`:** rolagem do conteúdo.
- **`Container`:** caixa de cada curiosidade, com fundo cinza escuro.
- **`Row`:** coloca o ícone de lâmpada ao lado do texto.
- **`Icon`:** lâmpada dourada.
- **`Expanded`:** garante que textos longos quebrem a linha em vez de estourar a tela.
- **`FutureBuilder`:** carrega a lista a partir do JSON.
- **`Text`:** conteúdo de cada curiosidade.
### Classes e JSON
Como cada curiosidade possui **apenas um texto**, não foi necessário criar uma classe própria: o `DataLoader` lê o JSON e devolve diretamente uma lista de textos (`List<String>`).
 
#### Estrutura do JSON (`curiosidades.json`)
```json
[
  { "texto": "<texto da curiosidade>" }
]
```