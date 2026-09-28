## Como os JSON funcionam
 
O projeto possui **5 arquivos JSON** na pasta `assets/data/`. Eles guardam todo o conteúdo do app, separado do código:
 
| Arquivo | Tipo | Classe Dart | Usado em |
|---|---|---|---|
| `filme.json` | Objeto único | `FilmeInfo` | Visão Geral, Enredo, Estatísticas |
| `personagens.json` | Lista | `Personagem` | Enredo (carrossel) |
| `elenco.json` | Lista | `MembroElenco` | Elenco |
| `curiosidades.json` | Lista | *(texto simples)* | Curiosidades |
| `opinioes.json` | Lista | `Opiniao` | Estatísticas |
 
### Caminho dos dados até a tela
```
arquivo .json (texto)
   → rootBundle.loadString   (lê o arquivo como texto)
      → jsonDecode           (transforma o texto em Map/List do Dart)
         → fromJson          (transforma cada Map em um objeto da classe)
            → FutureBuilder  (exibe na tela quando os dados estiverem prontos)
```
 
### Exemplo do método `fromJson`
```dart
factory Personagem.fromJson(Map<String, dynamic> json) {
  return Personagem(
    nome: json['nome'],
    descricao: json['descricao'],
    imagem: json['imagem'],
  );
}
```
 
### Por que usar JSON?
- **Separação:** o conteúdo (textos, listas) fica separado do código.
- **Facilidade de manutenção:** para trocar um texto ou adicionar um personagem, basta editar o arquivo JSON.
- **Reutilização:** a mesma classe e o mesmo arquivo podem ser usados em várias telas.
- **Organização:** cada tipo de informação tem o seu próprio arquivo.