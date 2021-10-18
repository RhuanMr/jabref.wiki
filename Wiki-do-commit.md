Seguindo os critérios estabelecidos pela disciplina foi elaborado um caso de teste para um método do Projeto Open Soucer JabRef, site que referencia documentos escritos em BibLatex e Latex.

O método escolhido foi o getAsLastFirstFirstLastNamesWithAnd, que formata a referencia de nomes com o termo and, os quais são utilizados quando há mais de um autor no artigo.

O método possuí 3 tipos de escolhas, Strings vazias que são retornadas com a String "", Strings com apenas 1 autor que retorna a Abreviação desse autor e Strings com mais de 1 autor, retornando também a forma abreviado do primeiro autor.
