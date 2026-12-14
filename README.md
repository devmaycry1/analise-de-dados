# Análise Exploratória dos Microdados do ENEM

## 1. Visão Geral

Este estudo investiga quais fatores impactam o desempenho dos estudantes no Exame Nacional do Ensino Médio (ENEM) ao longo de cinco anos: **2019, 2020, 2021, 2022 e 2023**. A análise utiliza os microdados oficiais disponibilizados pelo INEP e combina estatística descritiva, visualização de dados e regressões lineares.

As principais perguntas investigadas no relatório são:

- Alunos de escolas privadas apresentam desempenho melhor que os de escolas públicas?
- A renda familiar influencia o desempenho de forma consistente?
- A escolaridade dos pais impacta nas notas dos filhos?
- Existem diferenças relevantes entre estados e regiões do Brasil?
- Há diferenças de gênero entre as áreas avaliadas:
  - matemática: meninos tendem a obter notas mais altas?
  - redação e linguagens: meninas tendem a obter desempenho superior?

## 2. Dataset Utilizado

O notebook carrega o arquivo local `dados/enem_final_todos_anos.parquet` com os microdados oficiais do ENEM disponibilizados pelo INEP. O arquivo não é carregado por URL ou API: o carregamento é realizado diretamente com `pandas.read_parquet`.

| Grupo | Variáveis presentes no notebook |
|---|---|
| Identificação | `NU_INSCRICAO`, `NU_ANO` |
| Informações do participante | `TP_SEXO`, `TP_ESTADO_CIVIL`, `TP_COR_RACA`, `TP_NACIONALIDADE` |
| Educação | `TP_ESCOLA`, `Q001`, `Q002`, `SG_UF_ESC` |
| Contexto familiar | `Q005`, `Q006`, `Q008`, `Q025` |
| Notas das provas | `NU_NOTA_MT`, `NU_NOTA_LC`, `NU_NOTA_CN`, `NU_NOTA_CH`, `NU_NOTA_REDACAO` |

O carregamento inicial resultou em um conjunto com **9.536.004 registros e 52 colunas**. Para as estatísticas das cinco notas, o filtro manteve registros em que todas as notas eram maiores que zero e, após remover valores ausentes, foram utilizados **9.513.518 registros**.

Durante o relatório, as colunas originais foram renomeadas para nomes mais legíveis. As principais variáveis derivadas são:

- `Matemática`, `Linguagens`, `Natureza`, `Humanas` e `Redação`: notas das provas;
- `MEDIA_NOTAS`: média aritmética das cinco áreas;
- `ESCOLARIDADE_MAX`: maior código de escolaridade entre `Q001` e `Q002`;
- `Prova`, `Média`, `Escola`, `Sexo`, `Renda`, `Estado` e outras versões nomeadas usadas em gráficos e modelos.

## 3. Etapas da Análise (Pipeline)

### Coleta e carregamento

1. Importação de Pandas, NumPy, Matplotlib, Seaborn, Statsmodels e scikit-learn.
2. Leitura de `dados/enem_final_todos_anos.parquet`.
3. Inspeção do formato do dataset e das primeiras linhas.
4. Seleção e renomeação das variáveis relevantes para o estudo.

### Limpeza e pré-processamento

1. Remoção de registros em que Matemática, Linguagens, Ciências Humanas, Ciências da Natureza ou Redação tinham nota menor ou igual a zero.
2. Padronização dos nomes das variáveis de notas.
3. Remoção de valores ausentes nas colunas usadas em distribuições e agrupamentos.
4. Restrição das análises por tipo de escola aos códigos `2` (pública) e `3` (privada).
5. Criação de `MEDIA_NOTAS` pela média das cinco notas.
6. Criação de `ESCOLARIDADE_MAX` a partir da maior escolaridade informada para os pais.
7. Conversão de variáveis categóricas para códigos numéricos nas análises de correlação e regressão simples.
8. Criação de variáveis dummy com `pandas.get_dummies` na regressão múltipla.

### Análise Exploratória de Dados e visualizações

- Estatísticas descritivas das cinco notas.
- Histogramas com curva KDE e boxplots das notas.
- Histogramas e boxplots por tipo de escola.
- Médias gerais por estado e médias por estado e tipo de escola.
- Médias por estado e por prova.
- Médias por escolaridade dos pais, faixa de renda, gênero, cor/raça, acesso à internet, quantidade de banheiros, estado civil e quantidade de pessoas no domicílio.
- Mapa de calor das correlações entre variáveis selecionadas e `MEDIA_NOTAS`.
- Regressões lineares simples e uma regressão linear múltipla.

## 4. Principais Descobertas e Insights

### Distribuição e médias das notas

As estatísticas descritivas após o filtro das notas positivas foram:

| Nota | Média | Desvio padrão | Mínimo | Mediana | Máximo |
|---|---:|---:|---:|---:|---:|
| Matemática | 536.46 | 117.81 | 310.50 | 522.70 | 985.70 |
| Linguagens | 520.75 | 74.03 | 270.60 | 526.10 | 826.10 |
| Humanas | 526.15 | 87.32 | 293.20 | 530.10 | 862.60 |
| Natureza | 496.15 | 77.85 | 307.70 | 488.90 | 875.30 |
| Redação | 634.76 | 168.70 | 40.00 | 620.00 | 1000.00 |

### Diferenças regionais

Ao analisar a média geral entre estados, após o filtro de escolas públicas e privadas, os maiores valores registrados foram:

| Estado | Média geral |
|---|---:|
| MG | 579.746253 |
| RJ | 570.165941 |
| SP | 567.898552 |

Os menores valores foram:

| Estado | Média geral |
|---|---:|
| AM | 505.240027 |
| MA | 516.450385 |
| CE | 518.251459 |

### Correlações com a média das notas

As maiores correlações categorizadas pelo notebook foram:

- Renda familiar: `0.482446`;
- Tipo de escola: `0.426962`;
- Quantidade de banheiros no domicílio: `0.372005`;
- Escolaridade da mãe: `0.298922`;
- Escolaridade do pai: `0.236062`;
- Estado: `0.225476`;
- Internet em casa: `0.195728`.

Também apareceram correlação positiva fraca para sexo (`0.065875`) e quase nula para estado civil (`-0.007354`). Quantidade de pessoas no domicílio apresentou `-0.088496`, e cor/raça apresentou `-0.231557`.

### Regressões

- Tipo de escola: intercepto `346.03`, coeficiente `87.89` e R² `0.182`.
- Cor/raça: intercepto `578.42`, coeficiente `-19.16` e R² `0.054`.
- Quantidade de banheiros: intercepto `481.95`, coeficiente `37.55` e R² `0.141`.
- Quantidade de pessoas no domicílio: intercepto `558.53`, coeficiente `-6.17` e R² `0.008`.
- Estado civil: intercepto `543.04`, coeficiente `-2.45` e R² `0.000`.
- Escolaridade do pai: intercepto `476.28`, coeficiente `16.48` e R² `0.091`.
- Estado: intercepto `529.39`, coeficiente `1.52` e R² `0.019`.
- Renda familiar: intercepto `497.02`, coeficiente `10.70` e R² `0.233`.
- Sexo: intercepto `536.06`, coeficiente `11.34` e R² `0.004`.
- Modelo múltiplo com variáveis categóricas convertidas em dummy: R² `0.333` e R² ajustado `0.333`, com `2.450.797` observações.

No modelo múltiplo, destacam-se os coeficientes associados a tipo de escola (`35.0580`), renda familiar, escolaridade dos pais, estado, quantidade de banheiros, acesso à internet e sexo. Os resultados são associações obtidas pelas regressões do notebook e não implicam necessariamente causalidade.

## 5. Tecnologias e Bibliotecas

- Python;
- Pandas;
- NumPy;
- Matplotlib;
- Seaborn;
- Statsmodels;
- scikit-learn, especificamente `LinearRegression`.
- Jupyter Notebook ou VS Code com suporte a notebooks para executar o relatório.

## 6. Como Executar o Notebook

### Pré-requisitos

- Python 3;
- Jupyter Notebook ou VS Code com a extensão de Jupyter;
- acesso ao arquivo `dados/enem_final_todos_anos.parquet`.

### Instalação

Em um ambiente virtual ou terminal, instale os pacotes utilizados diretamente pelo notebook:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter
```

Na raiz do repositório, mantenha o arquivo de dados no seguinte caminho:

```text
dados/enem_final_todos_anos.parquet
```

### Jupyter Notebook

```bash
jupyter notebook
```

Abra `relatorio.ipynb` e execute as células na ordem apresentada.

### VS Code

1. Abra a pasta do projeto no VS Code.
2. Abra `relatorio.ipynb`.
3. Selecione um kernel Python.
4. Execute todas as células ou execute-as sequencialmente.

### Google Colab

1. Faça o upload de `relatorio.ipynb`.
2. Faça o upload do arquivo `dados/enem_final_todos_anos.parquet` para o caminho `dados/` do ambiente Colab.
3. Instale no Colab os pacotes necessários, caso ainda não estejam disponíveis:

```python
!pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```

4. Execute as células na ordem.

## 7. Licença

Este projeto está licenciado sob a **Licença MIT**. O arquivo [`LICENSE`](LICENSE) concede permissão gratuita para uso, cópia, modificação, fusão, publicação, distribuição, sublicenciamento e venda do software, desde que o aviso de copyright e a licença sejam incluídos nas cópias ou partes substanciais.

O software é fornecido “no estado em que se encontra”, sem garantias de qualquer tipo.
