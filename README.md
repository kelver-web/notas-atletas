# notas-atletas

Sistema simples para calcular média dos atletas de ginástica olímplica.

## Resumo do Projeto
- Este projeto tem como objetivo criar uma aplicação em JavaScript capaz de receber o nome e as notas de atletas, calcular a média de desempenho conforme as regras da competição e exibir os resultados de forma clara para o usuário.

## Introdução
- Em uma competição de ginástica artística, cada atleta realiza uma apresentação avaliada por cinco jurados, sendo que cada um avalia um critério diferente:

- ⏱️ Tempo de duração da apresentação
- 💡 Originalidade da coreografia
- 💪 Postura do atleta
- 🤸‍♀️ Dificuldade das acrobacias
- 🎵 Sincronismo

A regra de avaliação é simples:
- A média final é calculada com base nas três notas intermediárias, desconsiderando a maior e a menor nota dadas pelos jurados.

## Especificações Técnicas
A aplicação deve: Receber uma matriz de objetos, onde cada objeto representa um atleta e contém:
- nome: o nome do atleta (string);
- notas: um array com as cinco notas (números de 1 a 10).
- Calcular a média válida de cada atleta, desconsiderando a maior e a menor nota.
- Exibir no console:
- O nome do atleta;
- As notas obtidas
- A média calculada.

## Exemplo de estrutura de entrada
```
let atletas = [
  {
    nome: "Cesar Abascal",
    notas: [10, 9.34, 8.42, 10, 7.88]
  },
  {
    nome: "Fernando Puntel",
    notas: [8, 10, 10, 7, 9.33]
  },
  {
    nome: "Daiane Jelinsky",
    notas: [7, 10, 9.5, 9.5, 8]
  },
  {
    nome: "Bruno Castro",
    notas: [10, 10, 10, 9, 9.5]
  }
];
```
## Saída Esperada
```
Atleta: Cesar Abascal
Notas Obtidas: 10, 9.34, 8.42, 10, 7.88
Média Válida: 9.25

Atleta: Fernando Puntel
Notas Obtidas: 8, 10, 10, 7, 9.33
Média Válida: 9.11

Atleta: Daiane Jelinsky
Notas Obtidas: 7, 10, 9.5, 9.5, 8
Média Válida: 9

Atleta: Bruno Castro
Notas Obtidas: 10, 10, 10, 9, 9.5
Média Válida: 9.83
```
## Lógica de Cálculo
1- Ordenar as notas do atleta use o  .sort().<br/>
2- Eliminar a menor e a maior nota use o  .slice(1, 4).<br/>
3- Calcular a média das três notas restantes com .forEach() e .length.<br/>
4- Exibir os resultados com console.log().

## Como Executar
1- Clone este repositório: https://github.com/kelver-web/notas-atletas.git<br/>
2- Acesse a pasta do projeto: cd notas-atletas<br/>
3- Execute o código com Node.js: node notas-atletas.js <br/>
4- Lembre-se de ter o nodejs instalado na máquina<br/>

## Tecnologias Utilizadas
🟨 JavaScript (ES6+)<br/>
🧮 Lógica de programação<br/>
💻 Execução com Node.js

## Autor
- Projeto desenvolvido por [Kelver Alves]
- Contato: [kelverwt@gmail.com]
