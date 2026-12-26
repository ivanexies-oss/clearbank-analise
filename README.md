# Análise Financeira com Python

Notebook em Python que lê e valida um arquivo **CSV** de transações bancárias, agrupa os dados por mês, calcula métricas financeiras, sinaliza movimentações suspeitas, exporta o resultado em **JSON** e exibe um relatório mensal formatado.

Como requisitos opcionais, o projeto inclui uma versão alternativa com **pandas**, compara com a solução nativa, e gera um gráfico de barras empilhadas com **matplotlib**.

## O que o projeto faz

1. Lê o arquivo CSV de transações bancárias (id, data, cliente_id, tipo, valor, descricao e categoria).
2. Valida cada linha:
   - `id` numérico;
   - `cliente_id` preenchido;
   - `data` no formato `AAAA-MM-DD`;
   - `tipo` igual a `credito` ou `debito`;
   - `valor` numérico e maior que zero.
3. Agrupa as transações válidas por mês.
4. Gera, para cada mês, as métricas: quantidade de transações (contagem), total de crédito e total de débito (soma), saldo (crédito menos débito), média, maior valor e menor valor.
5. Sinaliza as transações suspeitas.
6. Exporta o resultado em um arquivo JSON chamado `relatorio.json`, salvo em um caminho do Google Drive.
7. Lê o `relatorio.json` e exibe o relatório mensal formatado.

## Requisitos opcionais

### Análise do arquivo CSV com pandas

Foi criado o arquivo `analise_pandas.py`, com uma função que realiza a leitura do CSV, o tratamento dos dados, o agrupamento por mês e a geração das métricas. Ao final, os dados tratados são retornados em um dicionário.

O resultado da análise com pandas foi comparado com o da solução nativa do projeto.

### Visualização com matplotlib

Foi implementado um gráfico de barras empilhadas com crédito e débito por mês, utilizando a biblioteca matplotlib.

## Como abrir o notebook

O notebook `.ipynb` está em um repositório público no GitHub e foi desenvolvido no **Google Colab**. Para abri-lo, use uma das opções:

- **Link direto no Colab:** [abrir desafio-final.ipynb no Colab](https://colab.research.google.com/github/ivanexies-oss/clearbank-analise/blob/main/desafio-final.ipynb).
- **Pelo menu do Colab:** acesse [colab.research.google.com](https://colab.research.google.com), vá em **Ver tudo > GitHub**, cole a URL do [repositório](https://github.com/ivanexies-oss/clearbank-analise) (sem o `.git` no final) e escolha o arquivo `.ipynb`.
- **Pelo próprio GitHub:** abra o arquivo `.ipynb` no [repositório](https://github.com/ivanexies-oss/clearbank-analise.git), que o GitHub exibe com o código e as saídas já geradas.

As células já estão executadas, então o código e os resultados podem ser avaliados sem rodar nada.

Caso queira executar o notebook, rode as células **de cima para baixo, em ordem**, e ajuste antes os caminhos do arquivo CSV e do `relatorio.json` no Google Drive. Na primeira célula que acessa o Drive, o Colab pede autorização de acesso.

## O que o notebook gera como saída

- **Arquivo `relatorio.json`** salvo no Google Drive, contendo:
  - `gerado_em`: data de geração;
  - `total_transacoes_validas` e `total_transacoes_invalidas`;
  - `resumo_mensal`: indicadores de cada mês;
  - `transacoes_suspeitas`: lista de transações que merecem atenção.
- **Relatório mensal impresso na tela**, a partir da leitura do `relatorio.json`, no formato abaixo. Ao final, são exibidos os totais de transações válidas e inválidas.
- **Comparativo** entre os resultados da solução nativa e da análise com pandas.
- **Gráfico de barras empilhadas** com crédito e débito por mês.

```
===== RELATÓRIO MENSAL =====

Mês: 07/2026
  Transações:    4
  Total crédito: R$ 15.000,00
  Total débito:  R$ 579,40
  Saldo:         R$ 14.420,60
  Média:         R$ 3.894,85
  Maior valor:   R$ 12.500,00
  Menor valor:   R$ 149,90

...

Total de transações válidas: 15
Total de transações inválidas: 5
```

## Link de entrega

Repositório no GitHub: [https://github.com/ivanexies-oss/clearbank-analise.git](https://github.com/ivanexies-oss/clearbank-analise.git)

## Estrutura do repositório

```   
clearbank-analise/
├── README.md              - Descrição do projeto
├── desafio-final.ipynb    - Notebook com o código e saídas salvas
└── grafico.png            - Gráfico gerado com matplotlib
```
