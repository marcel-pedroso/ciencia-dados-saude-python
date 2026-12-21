# Ciência de Dados e Saúde Pública com Python

Notebooks abertos da comunidade **Ciência de Dados e Saúde Pública com Python** (Instagram: [@pedroso_marcel](https://www.instagram.com/pedroso_marcel/)), do Laboratório de Informação em Saúde (LIS), Icict/Fiocruz, com apoio da Plataforma de Ciência de Dados aplicada à Saúde (PCDaS).

## Notebooks

| Notebook | Colab | Tema |
| :--- | :---: | :--- |
| [01_desbalanceamento_de_classes](notebooks/01_desbalanceamento_de_classes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcel-pedroso/ciencia-dados-saude-python/blob/main/notebooks/01_desbalanceamento_de_classes.ipynb) | Por que olhar além da acurácia em desfechos raros (dados sintéticos) |
| [02_sim_primeiro_notebook](notebooks/02_sim_primeiro_notebook.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcel-pedroso/ciencia-dados-saude-python/blob/main/notebooks/02_sim_primeiro_notebook.ipynb) | Seu primeiro notebook com o SIM: leitura oficial do DATASUS (RJ, 2024), dicionário e exploração inicial |
| [03_completude_sinasc](notebooks/03_completude_sinasc.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcel-pedroso/ciencia-dados-saude-python/blob/main/notebooks/03_completude_sinasc.ipynb) | Completude no SINASC com pandas: brancos, códigos de ignorado e evolução por ano e UF (DATASUS, 2020 a 2024) |
| [04_phq9_pns_pesos_amostrais](notebooks/04_phq9_pns_pesos_amostrais.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcel-pedroso/ciencia-dados-saude-python/blob/main/notebooks/04_phq9_pns_pesos_amostrais.ipynb) | Prevalência com pesos amostrais e variância de domínio (Questionário de Saúde do Paciente de 9 itens na PNS 2019, IBGE) |
| [05_vazamento_de_dados_saude](notebooks/05_vazamento_de_dados_saude.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcel-pedroso/ciencia-dados-saude-python/blob/main/notebooks/05_vazamento_de_dados_saude.ipynb) | Vazamento de informação na modelagem (*data leakage*) em registros de saúde: variável pós-desfecho, `GroupKFold`, `Pipeline` e IC por *bootstrap* por paciente (dados sintéticos) |

## Reprodutibilidade

Cada notebook é executado do zero duas vezes antes de ser publicado, com semente fixa, e precisa produzir as mesmas saídas nas duas execuções. As versões das bibliotecas estão em [requirements.txt](requirements.txt) e são impressas na primeira célula de código. Para instalar: `pip install -r requirements.txt`.

## Erratas

| Data | Notebook | Correção |
| :--- | :--- | :--- |
| 15/12/2026 | 01_desbalanceamento_de_classes | O limiar de decisão passou a ser escolhido por validação cruzada no treino, e não mais comparando limiares no conjunto de teste. Entraram também o intervalo de confiança da PR-AUC por bootstrap, a célula de versões e a seção de limitações. Os números do conjunto de teste não mudaram. |
| 21/12/2026 | 05_vazamento_de_dados_saude | Entrou a seção 4.1, com intervalos de confiança de 95% por *bootstrap* por paciente (1.000 reamostragens) para cada cenário e para a diferença em relação ao cenário correto. O título passou a ser "vazamento de informação na modelagem (*data leakage*)", para não ser confundido com violação de privacidade. Afirmações sobre modelos flexíveis e amostras menores foram marcadas como não demonstradas, e as limitações passaram a dizer que a magnitude dos efeitos decorre do gerador sintético. Por indicação da revisão independente, saiu da seção 2 o "IC95% aproximado entre dobras", que tratava as dobras como independentes. As métricas já publicadas não mudaram. |

## Como citar e compartilhar

Ao reutilizar, adaptar ou compartilhar qualquer material deste repositório, cite a comunidade e o autor e mantenha o aviso presente em cada notebook.

> Pedroso MM. Comunidade Ciência de Dados e Saúde Pública com Python (PCDaS/LIS/Icict/Fiocruz), 2026.

Licença: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br) (atribuição obrigatória, uso não comercial). Texto legal: https://creativecommons.org/licenses/by-nc/4.0/legalcode.pt


