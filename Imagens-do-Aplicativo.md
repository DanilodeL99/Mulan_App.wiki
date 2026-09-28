## Imagens do Aplicativo
 
As imagens ficam na pasta `img/` e são declaradas no `pubspec.yaml`, sendo carregadas com `Image.asset`.
 
| Pasta / arquivo | Usado em |
|---|---|
| `img/capa.jpg` | Banner da Visão Geral |
| `img/personagens/` | Cards do carrossel (Enredo) |
| `img/elenco/` | Fotos da página Elenco *(opcional)* |
 
Se uma imagem não existir, a tela exibe um ícone no lugar (`errorBuilder`), evitando que o app quebre.