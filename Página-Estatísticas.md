## Tela de Estatísticas
 
### Imagens do Protótipo da Página

> <img width="400" height="480" alt="Image" src="https://github.com/user-attachments/assets/0f483ea3-46cf-4176-b749-375cd886d9f9" />
 

 
### Descrição
Essa página possui a finalidade de apresentar **dados estatísticos do filme** e a **opinião do público**. No topo, três cartões lado a lado mostram a **nota geral**, a **porcentagem de aprovação** e a **quantidade de avaliações**. Abaixo, aparecem as **opiniões de quem já assistiu**, cada uma com o nome de quem avaliou, a nota dada (com uma estrela) e um comentário.
 
### Como a tela funciona
1. Os cartões de estatística usam os campos `notaGeral`, `aprovacao` e `totalAvaliacoes` do `filme.json`.
2. A lista de opiniões é lida do arquivo `opinioes.json`.
3. Cada opinião vira uma caixa com o nome do usuário à esquerda e a nota à direita.
### Widgets
- **`AppBar` + `IconButton`:** barra superior e botão de casa.
- **`SingleChildScrollView` + `Column`:** rolagem do conteúdo.
- **`Row` + `Expanded`:** deixam os três cartões de estatística lado a lado, com a mesma largura.
- **`Container`:** fundo de cada cartão de estatística (com uma linha dourada no topo) e de cada opinião.
- **`Icon`:** estrela dourada ao lado de cada nota.
- **`FutureBuilder`:** carrega os dados dos JSON.
- **`Text`:** valores, títulos e comentários.
### Classes e JSON
Os cartões de estatística usam a classe **`FilmeInfo`** (`filme.json`). Para as opiniões foi criada a classe **`Opiniao`**, com os atributos `usuario`, `nota` e `comentario`, lida do arquivo `opinioes.json`.
 
#### Estrutura do JSON (`opinioes.json`)
```json
[
  {
    "usuario": "<nome>",
    "nota": 9.0,
    "comentario": "<texto>"
  }
]
```