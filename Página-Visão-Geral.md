## Tela Inicial
 
### Imagens da Tela

<img width="400" height="500" alt="Image" src="https://github.com/user-attachments/assets/8269802e-fd6b-4c43-96b8-935c297474d3" />
 
### Parte de baixo da tela
> <img width="400" height="500" alt="Image" src="https://github.com/user-attachments/assets/f05d3b72-45a5-4890-bf29-6e83386868a6" />
 
### Descrição
Essa página é a **tela inicial** do aplicativo e possui a finalidade de apresentar o filme logo na abertura. No topo há um **banner grande** com a arte do filme, no estilo da "imagem de destaque" de sites de jogos e apps de streaming. Sobre a imagem aparecem o título, o ano de lançamento, os gêneros, a duração, a classificação indicativa e a nota geral. Abaixo do banner fica a sinopse curta do filme.
 
### Como a tela funciona
1. Ao abrir o app, a tela chama o `DataLoader.carregarFilme()`, que lê o arquivo `filme.json`.
2. Enquanto o arquivo não termina de ser lido, aparece um indicador de carregamento dourado.
3. Quando os dados chegam, a tela monta o banner e o texto usando as informações do objeto `FilmeInfo`.
### Widgets
- **`FutureBuilder`:** espera a leitura do JSON terminar e só então desenha a tela com os dados.
- **`SingleChildScrollView` + `Column`:** permitem que o conteúdo continue abaixo da tela estática, com rolagem.
- **`Stack`:** empilha elementos uns sobre os outros; foi usado para colocar o título e os selos **por cima** da imagem do banner.
- **`Image.asset`:** exibe a capa do filme a partir da pasta `img/`.
- **`Container` com `LinearGradient`:** cria a sombra que escurece a parte de baixo da imagem, para o texto branco ficar legível e a imagem se "misturar" ao fundo da tela.
- **`Row`:** deixa a classificação indicativa e a nota (com a estrela) lado a lado.
- **`Icon`:** a estrela dourada ao lado da nota.
- **`Text`:** todos os textos da página (título, ano, sinopse, etc.).
- **`SectionTitle`** (widget criado no projeto): título de seção com uma barra dourada na lateral e uma linha divisória, repetido em várias páginas para manter o padrão visual.
- **Rodapé de navegação:** para acessar as demais páginas.
### Classes e JSON
Foi criada a classe **`FilmeInfo`**, que representa as informações gerais do filme. Ela possui um método `fromJson` que converte o conteúdo do arquivo `filme.json` em um objeto Dart. Essa mesma classe é reutilizada nas páginas **Enredo** (sinopse completa) e **Estatísticas** (nota, aprovação e avaliações).
 
#### Estrutura do JSON (`filme.json`)
```json
{
  "titulo": "<titulo>",
  "anoLancamento": 1998,
  "duracao": "<duracao>",
  "classificacao": "<classificacao>",
  "generos": "<generos>",
  "notaGeral": 7.9,
  "aprovacao": 86,
  "totalAvaliacoes": "<total>",
  "sinopseCurta": "<texto>",
  "sinopseCompleta": "<texto>",
  "capa": "img/capa.jpg"
}
```
 
| Campo | Tipo | Para que serve |
|---|---|---|
| `titulo` | texto | Título exibido no banner |
| `anoLancamento` | número | Ano exibido abaixo do título |
| `duracao` | texto | Duração do filme |
| `classificacao` | texto | Selo de classificação indicativa |
| `generos` | texto | Gêneros do filme |
| `notaGeral` | número decimal | Nota exibida com a estrela |
| `aprovacao` | número inteiro | Porcentagem de aprovação (Estatísticas) |
| `totalAvaliacoes` | texto | Quantidade de avaliações (Estatísticas) |
| `sinopseCurta` | texto | Sinopse da Visão Geral |
| `sinopseCompleta` | texto | Resumo completo da página Enredo |
| `capa` | texto | Caminho da imagem do banner 