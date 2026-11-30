# Desafio 02 — Análise de acidentes nas rodovias federais

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13upkFLaCkQ-i9VoOukRYqkzw3rzCW4FU)

> Análise dos acidentes registrados nas rodovias federais brasileiras entre janeiro e outubro de 2026.

**Autoria:** Anita Rita da Silva Campos  
**Trabalho realizado individualmente.**

## Perguntas

1. Em quais dias da semana e horários ocorrem mais acidentes?
2. Quais causas de acidente geram mais vítimas graves?
3. A proporção de acidentes fatais é diferente entre plena noite e pleno dia?  
   *(Teste de hipótese)*

## Principais conclusões

- O **sábado** apresentou a maior quantidade de acidentes, com **9.849 ocorrências**.
- O horário com maior concentração de acidentes foi às **18 horas**, com **4.590 ocorrências**.
- A **ausência de reação do condutor** apresentou o maior número total de vítimas graves, com **3.130 vítimas**.
- **Transitar na contramão** apresentou aproximadamente **0,92 vítima grave por ocorrência**.
- A proporção de acidentes fatais foi de **10,16% em plena noite** e de **4,99% em pleno dia**.
- O teste de duas proporções apresentou valor-p **inferior a 0,000001**, indicando uma diferença estatisticamente significativa entre os dois períodos.

## Arquivos

- analise_acidentes_prf.ipynb: notebook com a análise completa;
- dados/Dados Abertos de Acidentes da PRF_Acidentes 2026 (Agrupados por ocorrência).xlsx: base original, sem alterações;
- requirements.txt: lista das bibliotecas necessárias para executar o notebook;
- README.md: apresentação do projeto, perguntas e principais conclusões.

## Como visualizar

Clique no arquivo `analise_acidentes_prf.ipynb` neste repositório para visualizar o código, as tabelas, os gráficos e as conclusões.

Também é possível clicar no botão **Abrir no Colab**, no início desta página, para abrir o notebook no Google Colab.

## Como executar no Google Colab

1. Clique no botão **Abrir no Colab** no início desta página.
2. Caso solicitado, entre na conta do Google.
3. No Colab, selecione **Ambiente de execução → Executar tudo**.
4. Confirme se todas as células foram executadas sem erros.

> O notebook utiliza uma base armazenada na pasta `dados/`. Para executar uma cópia do notebook, mantenha a mesma estrutura de pastas usada neste repositório.
