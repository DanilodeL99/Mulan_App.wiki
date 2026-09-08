### Imagens do Protótipo da Página
<img width="300" height="400" alt="Image" src="https://github.com/user-attachments/assets/ebd27693-4384-4c9d-b1bd-6027b52432a3" />
 
### Descrição
Essa página possui a finalidade de apresentar dados estatísticos mais precisos sobre o filme, como a sua nota geral, percentual de aprovação, quantidade de avaliações e opiniões de exemplo de quem assistiu.
 
### Widgets
- `SingleChildScrollView` junto do `Column` para fazer com que o conteúdo continue abaixo da tela estática.
- Será utilizado a `AppBar` para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o `IconButton` para retornar à Visão Geral.
- Será utilizado o `Row` para deixar os cartões de estatísticas (nota geral, aprovação, avaliações) um ao lado do outro.
- Será utilizado o `Container` para o fundo de cada cartão de estatística e de cada opinião.
- Para cada texto presente será utilizado o `Text`.
- Será utilizado o `BottomNavigationBar` (rodapé) para navegação entre as páginas.
### Classe utilizada
Foi criada uma classe `Opiniao` para facilitar a criação da lista de opiniões de exemplo. A classe possui os atributos `usuario` (nome de quem avaliou), `nota` (nota dada ao filme) e `comentario` (texto da opinião).
 
```dart
class Opiniao {
  final String usuario;
  final double nota;
  final String comentario;
}
```