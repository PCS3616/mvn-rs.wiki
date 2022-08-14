# Iniciando com Rust
Rust é uma linguagem de programação de sistemas moderna, multi-paradigmas, performática e _type-safety_.

Ela traz diversos conceitos diferentes como _Ownership_, tratamento de erro com 'Option<_>' e 'Result<_,_>', Algebric Data types e Traids. Recomendamos fortemente começar com o básico da linguagem e se aprofundar nesses conceitos. Ótimas referencias são o [Rust Book [Ingles]](https://doc.rust-lang.org/book/) e [Exercícios no exercim](https://exercism.org/tracks/rust).

# O parser
Parser são altamente difundidos na computação, usados para fazer analisador lexos a grandes linguagens de programação. 
Por se tratar de uma tarefa comum aproveitamos da incrível biblioteca [**nom**](https://github.com/Geal/nom).

O nom fornece funções básicas para parser string, que podem ser compostas e mapeadas. Podendo partir de pequenos pedaços que são compostos para formar parsers mais complexos.

Além disso permite a criação de mensagens de erro intuitivas com o [nom_locate](https://github.com/fflorent/nom_locate).

### Referencias
- [Parsing Text with Nom - adam chalmers](https://blog.adamchalmers.com/nom-chars/)
- [Rust - Writing Parsers With nom Parser Combinator Framework - Ivan Velichko](https://iximiuz.com/en/posts/rust-writing-parsers-with-nom/)
- [nom docs](https://github.com/Geal/nom/tree/main/doc)
  - [Making a new parser from scratch](https://github.com/Geal/nom/blob/main/doc/making_a_new_parser_from_scratch.md)
  - [Nom Recipes](https://github.com/Geal/nom/blob/main/doc/nom_recipes.md)
  - [List of parsers and combinators](https://github.com/Geal/nom/blob/main/doc/choosing_a_combinator.md)
- [nom refs](https://docs.rs/nom/latest/nom/) - Todas as funções estão documentadas e tem exemplos

# Geração do binário
Conforme ensinado em aula esse programa lê uma 1° vez o código mapeando os labels (em uma [BTreeMap](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html)) e depois substituindo o label e montando os valores.