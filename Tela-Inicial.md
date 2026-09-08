# Mulan App
 
Protótipo de aplicativo em Flutter com a finalidade de apresentar o filme Mulan (1998)
 
---
 
## 🏠 Visão Geral (tela inicial)
 
### Imagens do Protótipo da Página
<img width="300" height="400" alt="Image" src="https://github.com/user-attachments/assets/93aa9f14-c349-4152-96e8-9a73c2c05db5" />
 
### Resumo
Mulan (1998) conta a história de uma jovem chinesa que, para salvar seu pai idoso de ser convocado ao exército imperial, se disfarça de homem e se alista secretamente para lutar contra os invasores Huns. Acompanhada pelo dragão Mushu, ela precisa provar seu valor como soldado sem revelar sua verdadeira identidade, tornando-se peça fundamental na defesa da China.
 
### Dados estatísticos
- **Data de Lançamento:** 19/06/1998 (Estados Unidos)
- **Duração do filme:** 1:28:00
- **Produtora:** Walt Disney Pictures, Walt Disney Feature Animation
### Descrição da página
Essa página é a **tela inicial** do aplicativo (a tela de Início foi removida do protótipo) e tem a finalidade de apresentar um resumo do filme, sua capa, classificação indicativa e nota geral, além de dar acesso à Galeria de Imagens e, pelo rodapé, às demais páginas do app.
 
### Widgets
- `SingleChildScrollView` junto do `Column` para fazer com que o conteúdo continue abaixo da tela estática.
- Para a imagem da capa do filme será utilizado o `Image`.
- Será utilizado a `AppBar` para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o `IconButton`, ficando responsável por retornar à Visão Geral a partir de qualquer outra página.
- Será utilizado o `Row` para deixar os itens principais (capa do filme e texto à direita) um ao lado do outro.
- Para cada texto presente será utilizado o `Text`.
- Para deixar os selos de classificação e avaliação um ao lado do outro será utilizado um `Row`.
- O botão **"Ver Galeria de Imagens"** será um `OutlinedButton` que leva o usuário até a página de Galeria.
- Será utilizado o `BottomNavigationBar` (rodapé) para permitir a navegação até as demais páginas do app.
