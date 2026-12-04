# Lógica Proposicional e Tabelas Verdade

Exercício de lógica: representar 10 sentenças em linguagem simbólica, usando os conectivos lógicos apropriados, e montar a tabela verdade de cada uma, analisando todas as combinações de verdadeiro (V) e falso (F).

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `tabelas_verdade.pdf` | Documento final com a legenda dos conectivos e as 10 tabelas verdade |
| `gerar_tabelas.py` | Script em Python que gera o PDF |
| `README.md` | Este arquivo |

## Conectivos utilizados

| Conectivo | Símbolo | Regra |
|---|---|---|
| E (conjunção) | ∧ | Verdadeiro apenas se ambas as proposições forem verdadeiras |
| OU (disjunção) | ∨ | Verdadeiro se pelo menos uma das proposições for verdadeira |
| SE...ENTÃO (condicional) | → | Falso apenas quando a primeira é V e a segunda é F |
| SE E SOMENTE SE (bicondicional) | ↔ | Verdadeiro quando ambas têm o mesmo valor |

## Sentenças e representações

| # | Sentença | Proposições | Forma simbólica |
|---|---|---|---|
| 1 | Eu estudei para a prova e fiz todos os exercícios. | P: estudei para a prova; Q: fiz todos os exercícios | P ∧ Q |
| 2 | Eu vou ao cinema ou fico em casa assistindo séries. | P: vou ao cinema; Q: fico em casa assistindo séries | P ∨ Q |
| 3 | Se eu acordar cedo, então conseguirei pegar o ônibus. | P: acordo cedo; Q: consigo pegar o ônibus | P → Q |
| 4 | Se eu estudar muito, então passarei na prova e ganharei um presente. | P: estudo muito; Q: passo na prova; R: ganho um presente | P → (Q ∧ R) |
| 5 | Eu vou jogar videogame ou vou estudar lógica de programação. | P: jogo videogame; Q: estudo lógica de programação | P ∨ Q |
| 6 | Eu comi pizza e tomei refrigerante. | P: comi pizza; Q: tomei refrigerante | P ∧ Q |
| 7 | Se eu tiver dinheiro, então viajarei nas férias. | P: tenho dinheiro; Q: viajo nas férias | P → Q |
| 8 | Eu lerei um livro se e somente se terminar meu trabalho. | P: leio um livro; Q: termino meu trabalho | P ↔ Q |
| 9 | Se estiver sol, então irei à praia ou ao parque. | P: está sol; Q: vou à praia; R: vou ao parque | P → (Q ∨ R) |
| 10 | Eu farei um bolo se e somente se comprar os ingredientes. | P: faço um bolo; Q: compro os ingredientes | P ↔ Q |

## Observações

- Tabelas com 2 proposições têm 4 linhas (2²); as das sentenças 4 e 9, com 3 proposições, têm 8 linhas (2³).
- Nas sentenças 4 e 9 há uma coluna intermediária (`Q ∧ R` e `Q ∨ R`) para mostrar o passo a passo da resolução.
- O "ou" das sentenças 2 e 5 foi tratado como **ou inclusivo**, conforme a regra do conectivo ∨.
- No PDF, resultados verdadeiros aparecem em verde e falsos em vermelho.
