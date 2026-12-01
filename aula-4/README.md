# Aula 4: Frameworks CSS e interfaces web (Unidade 6)

Desenvolvimento de Interface · ADS · CEUB · Profa. Kadidja Valéria

## Integrante
Rafael Lopes Bassan (RA: 22612654)

## Conteúdo
| Pasta | Descrição |
|---|---|
| `calculadora-media/` | Calculadora de média de duas notas com Bootstrap e Vue |

## Como executar
1. Abra a pasta `calculadora-media/`.
2. Abra o arquivo `index.html` no navegador (ou com o Live Server do VS Code).
3. É preciso acesso à internet para carregar o Bootstrap e o Vue.

## Testes
| Entrada ou ação | Resultado esperado | O que observamos |
|---|---|---|
| 8 e 6 | Média 7,0 · Aprovado | Média 7,0 · Aprovado |
| 6,5 e 7 | Média 6,75 · Em recuperação | Média 6,75 · Em recuperação |
| 0 e 10 | Média 5,0 · Em recuperação | Média 5,0 · Em recuperação |
| 11 e 8 | O navegador indica que 11 excede o limite. | O navegador avisou que o valor deve ser menor ou igual a 10. |
| Primeiro campo vazio e 8 | O navegador solicita o preenchimento. | O navegador pediu para preencher o campo. |
| Alterar uma nota depois de calcular | A mensagem anterior desaparece. | A mensagem sumiu ao digitar. |
| Diminuir e ampliar a janela | Os campos passam de uma coluna para duas a partir de 768 px. | Uma coluna na tela estreita e duas na tela larga. |

## Responsividade
Tela estreita: os campos Nota 1 e Nota 2 ficam um embaixo do outro, ocupando a linha inteira (`col-12`).

![Tela estreita](calculadora-media/captura-tela-estreita.png)

Tela larga: a partir de 768 px cada campo ocupa metade da linha (`col-md-6`), lado a lado.

![Tela larga](calculadora-media/captura-tela-larga.png)

## Fechamento individual
**Qual classe do Bootstrap ajudou a organizar os campos?** As classes `col-12 col-md-6` dentro de `row`: cada campo ocupa a linha toda em telas estreitas e metade a partir de 768 px.

**Qual instrução do Vue chamou o cálculo ao enviar o formulário?** `@submit.prevent="calcular"`, que chama o método `calcular` e impede que a página recarregue.
