# MVP — Análise de Dados e Boas Práticas

**Análise exploratória e pré-processamento de dados de evasão de clientes (*churn*) em telecomunicações**

Autor: Hamilton Maia Christovam
Dataset: *Telco Customer Churn* (IBM Sample Data Sets)
Notebook no Google Colab: [https://colab.research.google.com/drive/1yHx7zZHrUp74SmuMLamNOGjOm3cM4JeB](https://colab.research.google.com/github/hmaiac-ops/MVP-Analise-de-Dados-e-Boas-Praticas/blob/main/MVP_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas_(40530010055_20260_02).ipynb#scrollTo=mvp-001)

---

## Sobre o projeto

Este repositório reúne o MVP da disciplina de Análise de Dados e Boas Práticas. O trabalho faz uma análise exploratória e a preparação de uma base de clientes de uma operadora de telecomunicações, com foco no cancelamento do serviço (*churn*). O notebook é o relatório completo: reúne o código, os resultados, as interpretações, as decisões e as limitações.

O trabalho termina na preparação dos dados. Nenhum modelo de aprendizado de máquina é treinado ou comparado.

## Problema e perguntas

Entender quais características de contrato, serviços contratados e cobrança estão associadas ao cancelamento pode ajudar a pensar em ações de retenção. Cada linha da base representa um cliente (unidade de observação).

As quatro perguntas investigadas:

| Pergunta | Descrição |
|---|---|
| **H1** | Clientes com contrato mensal (*Month-to-month*) têm proporção de *churn* maior do que clientes com contrato de um ou dois anos? |
| **H2** | Clientes que cancelam têm menor tempo de permanência (`tenure`) e cobrança mensal (`MonthlyCharges`) mais alta do que os que permanecem? |
| **H3** | A ausência de `OnlineSecurity` e `TechSupport` está associada a taxas de cancelamento mais altas entre os assinantes de internet? |
| **H4** | Clientes com fatura digital (`PaperlessBilling`) e pagamento por cheque eletrônico (*Electronic check*) concentram mais *churn* do que os das demais formas de pagamento? |

Se os dados forem usados depois em um modelo preditivo, o problema seria de classificação binária supervisionada, com `Churn` como alvo.

## Dados

- **Fonte original:** IBM Sample Data Sets, conjunto *Telco Customer Churn* (operadora fictícia). Documentação: https://community.ibm.com/community/user/businessanalytics/blogs/steven-macko/2019/07/11/telco-customer-churn-1113
- **Arquivo utilizado:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`, obtido na página do dataset no Kaggle em 23/11/2026: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **Dimensões:** 7.043 linhas e 21 colunas, com 26,54% de clientes que cancelaram (`Churn == 'Yes'`).
- **Recorte:** transversal (sem coluna de data) e sem filtros aplicados sobre os dados originais.
- **Condições de uso:** conjunto público de exemplo, sem informações pessoais identificáveis. A licença vigente deve ser consultada na página do dataset.

O dicionário completo das variáveis está na Seção 2.2 do notebook.

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `README.md` | Este arquivo |
| `MVP_Análise_de_Dados_e_Boas_Práticas__(40530010055_20260_02).ipynb` | Relatório completo do MVP, com código, interpretações e decisões |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Dados originais, lidos pelo notebook |

## Como reproduzir

1. Abra o notebook no Google Colab, pelo link acima ou enviando o arquivo `.ipynb` deste repositório.
2. Execute todas as células na ordem (**Ambiente de execução → Executar tudo**).

O notebook lê o CSV direto deste repositório pela URL `raw` do GitHub, então não precisa de conta pessoal, credenciais nem arquivos locais. É necessário apenas acesso à internet.

**Dependências** (versões do ambiente em que o notebook foi executado):

| Pacote | Versão |
|---|---|
| Python | 3.13 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |

Para executar fora do Colab, instale as bibliotecas (`pip install pandas numpy matplotlib seaborn jupyter`) e abra o notebook no Jupyter. A célula de carregamento continua lendo o CSV pela URL do GitHub.

A semente aleatória está fixada em 42 (`SEED`), embora este MVP não tenha etapas aleatórias relevantes.

## Estrutura do notebook

1. **Problema e perguntas:** contexto, unidade de observação, hipóteses H1 a H4 e objetivo analítico.
2. **Fonte e significado dos dados:** proveniência, condições de uso e dicionário das variáveis.
3. **Ambiente e carregamento:** importações, versões das bibliotecas e leitura dos dados.
4. **Análise exploratória:** dimensões, tipos e qualidade dos dados (ausências, duplicidades, inconsistências e valores extremos), estatísticas descritivas, distribuição das classes, seis figuras com interpretação e tabelas de verificação por estratos.
5. **Pré-processamento e decisões:** plano e prevenção de vazamento, decisões D1 a D3 com comparação entre alternativas, e estado final dos dados.
6. **Respostas e conclusão:** resposta a cada pergunta, limitações, próximos passos e referências.
7. **Checklist de entrega:** onde cada item do enunciado está no notebook.

## Principais resultados

| Pergunta | Resposta |
|---|---|
| **H1** | Sustentada. O churn é de 42,71% no contrato mensal, contra 11,27% (um ano) e 2,83% (dois anos), e a diferença se mantém dentro de cada faixa de permanência. |
| **H2** | Sustentada em parte. A permanência de quem cancelou é menor (mediana de 10 contra 38 meses), mas a cobrança mensal mais alta aparece só na base inteira: dentro de cada tipo de internet, a mediana de quem cancelou é menor ou igual. |
| **H3** | Sustentada, com ressalvas. Entre assinantes de internet, o churn é de 41,77% sem `OnlineSecurity` (14,61% com) e de 41,64% sem `TechSupport` (15,17% com). |
| **H4** | Sustentada. A combinação de cheque eletrônico com fatura digital tem 49,77% de churn, contra 18,90% nos demais clientes. |

Todos os resultados descrevem associações observadas nesta amostra. Não indicam causa, e as diferenças não foram submetidas a testes estatísticos.

## Decisões de pré-processamento

| Decisão | Resumo |
|---|---|
| **D1** — `TotalCharges` | A coluna vem como texto e tem 11 valores em branco, todos em clientes com `tenure == 0`. Foi convertida para número, com os valores em branco preenchidos com 0. Alternativas comparadas: mediana, remover as 11 linhas e manter ausente. |
| **D2** — Faixas de `tenure` | Criação de quatro faixas fixas (`0-12m`, `13-24m`, `25-48m`, `49-72m`). Comparadas com quartis (`pd.qcut`). |
| **D3** — Codificação | A codificação escolhida gera 27 colunas (26 variáveis explicativas e o alvo `Churn` em 0/1), sem colunas redundantes. Foi comparada com um `get_dummies` direto, que geraria 51 colunas, com 29 pares de colunas perfeitamente colineares. |

O notebook mantém três versões dos dados: `df_raw` (original, nunca alterada), `df_prep` (legível, com tipos corrigidos) e `df_encoded` (numérica, para uso futuro).

Nenhuma transformação aprende parâmetros a partir dos dados, por isso não foi feita divisão treino/teste nesta etapa. Em uso preditivo, a divisão estratificada deve vir antes de qualquer imputação por estatística, escalonamento ou codificação ajustada.

## Limitações

- A base é transversal e não tem histórico mês a mês, nem fatores externos como ofertas de concorrentes ou motivo do cancelamento.
- Os resultados são associações observadas e não permitem afirmar causa e efeito nem generalizar para outras operadoras ou períodos.
- O valor 0 em `TotalCharges` é uma suposição apoiada em `tenure == 0`. A base não informa se houve cobrança inicial.
- Não foi feito controle de várias variáveis ao mesmo tempo: contrato, tipo de internet e forma de pagamento estão relacionados entre si.

## Próximos passos

- Dividir os dados de forma estratificada por `Churn`.
- Ajustar codificação e escalonamento apenas no conjunto de treino.
- Avaliar modelos de classificação com métricas adequadas ao desbalanceamento (recall, F1 ou AUC).
- Investigar o perfil dos clientes de fibra óptica, que combinam mensalidade alta e churn de 41,89%.

## Referências

- IBM. *Telco customer churn* (IBM Sample Data Sets). IBM Community, 2019. Disponível em: https://community.ibm.com/community/user/businessanalytics/blogs/steven-macko/2019/07/11/telco-customer-churn-1113
- Kaggle. *Telco Customer Churn* (arquivo `WA_Fn-UseC_-Telco-Customer-Churn.csv`). Disponível em: https://www.kaggle.com/datasets/blastchar/telco-customer-churn. Acesso em: 23 nov. 2026.
- Enunciado e template do MVP da disciplina de Análise de Dados e Boas Práticas (estrutura do notebook).

As bibliotecas utilizadas e suas versões estão listadas na seção "Como reproduzir".
