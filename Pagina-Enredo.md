## Página Enredo
 
### Imagens do Protótipo da Página
<img width="300" height="400" alt="Image" src="https://github.com/user-attachments/assets/5229c64e-48f7-4a95-9ee2-46f8df3c80f1" />
 
### Descrição
Essa página possui a finalidade de apresentar o enredo completo do filme, além de mostrar os personagens principais da trama por meio de um **carrossel de imagens**, no estilo de sites de apresentação de personagens de jogos gacha (como Nikke: Goddess of Victory e Girls' Frontline 2).
 
### Widgets
- `SingleChildScrollView` junto do `Column` para fazer com que o conteúdo continue abaixo da tela estática.
- Será utilizado a `AppBar` para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o `IconButton` para retornar à Visão Geral.
- Para cada texto presente será utilizado o `Text`.
- Será utilizado um `ListView` horizontal (dentro de um `SizedBox`) para criar o carrossel de personagens, permitindo arrastar os cards para o lado.
- Cada card de personagem utiliza `Image` para a imagem e `Text` para o nome, organizados em uma `Column`.
- Será utilizado o `BottomNavigationBar` (rodapé) para navegação entre as páginas.
### Classe utilizada
Foi criada uma classe `Personagem` para facilitar a criação dos cards exibidos no carrossel. A classe possui os atributos `nome` (nome do personagem), `descricao` (breve descrição) e `imagemUrl` (imagem exibida no card).
 
```dart
class Personagem {
  final String nome;
  final String descricao;
  final String imagemUrl;
}
```