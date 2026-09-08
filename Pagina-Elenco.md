## 🎭 Página Elenco
 
### Imagens do Protótipo da Página
<img width="300" height="400" alt="Image" src="https://github.com/user-attachments/assets/80ad96d9-c20d-4fe5-ae41-8c1e1fe7521f" />
 
### Descrição
Essa página possui a finalidade de mostrar quais foram os dubladores responsáveis por dar voz aos personagens do filme na versão original.
 
### Widgets
- `SingleChildScrollView` junto do `Column` para fazer com que o conteúdo continue abaixo da tela estática.
- Será utilizado a `AppBar` para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o `IconButton` para retornar à Visão Geral.
- Será utilizado o `CircleAvatar` para representar a imagem de cada membro do elenco.
- Será utilizado o `Row` para posicionar a imagem ao lado do nome/função de cada membro.
- Para cada texto presente será utilizado o `Text`.
- Será utilizado o `BottomNavigationBar` (rodapé) para navegação entre as páginas.
### Classe utilizada
Foi criada uma classe `MembroElenco` para facilitar a criação da lista do elenco. A classe possui os atributos `personagem` (nome do personagem) e `dubladorOriginal` (nome de quem dublou o personagem na versão original).
 
```dart
class MembroElenco {
  final String personagem;
  final String dubladorOriginal;
}
```