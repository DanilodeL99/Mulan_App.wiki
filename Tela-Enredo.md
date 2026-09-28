## Tela do Enredo
 
### Imagens do Protótipo da Página
> <img width="396" height="556" alt="Image" src="https://github.com/user-attachments/assets/d0c72a9f-a5d6-4601-bea9-403a48e521a0" />
 
### Descrição
Essa página possui a finalidade de apresentar o **enredo completo** do filme e os **personagens principais**. Os personagens aparecem em um **carrossel horizontal de imagens**, no estilo dos sites de apresentação de personagens de jogos gacha: o usuário arrasta para o lado e vai vendo cada personagem em um card com borda dourada e o nome sobre a imagem. Abaixo do carrossel fica o resumo completo da história.
 
### Como a tela funciona
1. A tela exibe o carrossel, que carrega a lista de personagens do arquivo `personagens.json`.
2. Em paralelo, o resumo do enredo é lido do campo `sinopseCompleta` do `filme.json`.
3. Cada card do carrossel mostra a imagem do personagem (da pasta `img/personagens/`) com o nome sobre um gradiente escuro na base.
### Widgets
- **`AppBar`:** barra superior do aplicativo, com o título da página.
- **`IconButton` (ícone de casa):** volta para a Visão Geral, usando `Navigator.popUntil`.
- **`SingleChildScrollView` + `Column`:** rolagem do conteúdo.
- **`ListView` (horizontal):** cria o carrossel de personagens, permitindo arrastar os cards para o lado.
- **`Container`:** cada card possui uma borda dourada e um brilho (sombra dourada) ao redor.
- **`Stack`:** sobrepõe o nome do personagem e a pequena tarja dourada do topo à imagem.
- **`Image.asset`:** foto de cada personagem.
- **`FutureBuilder`:** carrega os dados dos JSON (personagens e sinopse).
- **`Text`:** nome dos personagens e texto do enredo.
### Classes e JSON
Foi criada a classe **`Personagem`**, com os atributos `nome`, `descricao` e `imagem`. Cada objeto dessa classe vira um card do carrossel. Os dados vêm do arquivo `personagens.json`, que é uma **lista** de personagens.
 
#### Estrutura do JSON (`personagens.json`)
```json
[
  {
    "nome": "<nome do personagem>",
    "descricao": "<descricao>",
    "imagem": "<caminho da imagem>"
  }
]
```
 
#### Personagens do carrossel
| Personagem | Papel na história |
|---|---|
| Fa Mulan | Protagonista que se disfarça de homem para lutar no lugar do pai |
| Mushu | Pequeno dragão guardião que se torna aliado de Mulan |
| Li Shang | Capitão responsável por treinar os recrutas |
| Fa Zhou | Pai de Mulan, veterano de guerra |
| Shan Yu | Líder dos Huns e principal antagonista |