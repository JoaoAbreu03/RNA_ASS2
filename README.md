# Assignment 2 – Redes Neuronais Artificiais (2026/27)

Regressão com redes neuronais feed-forward: comparação de **3 arquiteturas** (A, B, C) e **3 algoritmos de treino** (mini-batch GD, Adam e BFGS) em **2 datasets**:

| Dataset | Tipo | Alvo |
|---|---|---|
| `Concrete_Data.csv` (UCI) | regressão estática | resistência do betão (MPa) |
| `daily-minimum-temperatures-in-me.csv` (Kaggle) | série temporal | temperatura mínima do dia seguinte (°C) |

## Ficheiros

| Ficheiro | O que é |
|---|---|
| `main_assignment2.m` | Script que corre o estudo completo (é o único que se corre) |
| `ann_lib.m` | Biblioteca com todas as funções; `L = ann_lib()` devolve uma estrutura com um handle por função |
| `Concrete_Data.csv`, `daily-minimum-temperatures-in-me.csv` | Dados |
| `figuras/` | Figuras geradas (PNG), criada pelo script |
| `resultados/` | Resultados gravados, criada pelo script (ver abaixo) |

## Como correr

1. Abrir o MATLAB (R2007a ou mais recente) ou o GNU Octave.
2. Mudar para esta pasta:
   ```matlab
   cd('C:\Redes Neuronais\projeto 2\matlab')
   ```
3. Correr:
   ```matlab
   main_assignment2
   ```

Não é preciso correr o `ann_lib.m`: o main chama-o. O main começa com `clear all; rehash;`, por isso usa sempre a versão atual da biblioteca.


## Estrutura do main

O main tem uma parte de configuração comum e depois **uma parte inteira por dataset**, com as mesmas etapas :

| Etapa | Concrete | Melbourne | O que faz |
|---|---|---|---|
| 1 | A.1 | B.1 | Leitura e inspeção inicial |
| 2 | A.2 | B.2 | Limpeza dos dados |
| 3 | A.3 | B.3 | Análise exploratória (EDA) |
| 4 | A.4 | B.4 | Feature engineering |
| 5 | A.5 | B.5 | Divisão treino / validação / teste |
| 6 | A.6 | B.6 | Normalização (só com o treino) |
| 7 | A.7 | B.7 | Modelos de referência |
| 8 | A.8 | B.8 | Arquiteturas e verificação do gradiente |
| 9 | A.9 | B.9 | Afinação do learning rate (validação) |
| 10 | A.10 | B.10 | Experiências finais (30 runs) |
| 11 | A.11 | B.11 | Resultados e avaliação no teste |

As funções da biblioteca são genéricas: servem para qualquer CSV numérico. Um CSV com uma coluna de datas é tratado como série temporal; sem datas, como regressão estática.

## Resultados gerados

**Pasta `resultados/`**

| Ficheiro | Conteúdo |
|---|---|
| `tuning.mat` | Afinação do learning rate (erro de validação por learning rate e seed) |
| `final.mat` | As 540 runs finais: curvas de treino/validação, métricas de teste, previsões, tempos |
| `tabelas.txt` | Tabelas finais (referências, tabela 3×3, MAE, comparação dos algoritmos) |
| `progresso.txt` | Registo do progresso, com a hora de cada passo |
| `output_main.txt` | Cópia de tudo o que o main escreve no ecrã |

**Pasta `figuras/`**

| Figuras | Conteúdo |
|---|---|
| `concrete_*`, `melbourne_*` | EDA, escolha da janela p e divisão cronológica |
| `tuning_*` | Afinação do learning rate |
| `progresso_*`, `progresso_tempo_*` | Curvas de treino e validação (mediana e Q1–Q3) contra epoch-equivalentes e contra o tempo |
| `boxplot_*` | RMSE de teste das 9 combinações |
| `comparacao_*` | Comparação direta dos algoritmos |
| `previsoes_*` | Previsões no teste e histograma dos resíduos |


## Requisitos

- MATLAB R2007a ou mais recente, ou GNU Octave.
- Sem toolboxes: ACF/PACF, boxplots e o teste de Wilcoxon estão implementados na biblioteca.
