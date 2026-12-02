# Previsão de tempo Seatlle (RNN)

## Sumário

1. Descrição
2. Integrantes
3. Estrutura do repositório
4. Dados
5. Ferramentas
6. Etapas do projeto
7. Resultados
8. Limitações
9. Possíveis melhorias
10. Instruções de execução
11. Declaração de uso de inteligência artificial

## 1. Descrição

Este projeto prevê a temperatura máxima do dia seguinte a partir dos dados climáticos dos 14 dias anteriores. Para isso, foi treinada uma rede neural LSTM (Long Short-Term Memory), uma variante de RNN (rede neural recorrente) criada para reduzir o problema do esquecimento em sequências, o que a torna uma escolha comum para séries temporais.

O trabalho segue um fluxo completo de aprendizado de máquina: preparação e normalização dos dados, divisão em treino, validação e teste, definição de baselines, treinamento do modelo, comparação com as baselines e análise de acertos, erros e limitações. O desempenho da LSTM é comparado com duas previsões simples, para verificar se a rede neural realmente agrega valor.

**Problema:** regressão, ou seja, prever um valor numérico (a temperatura máxima, em graus Celsius) do dia seguinte.

## 2. Integrantes

- Breno Sadoque Alves Dias
- Gabriel Silva dos Santos
- José Guilherme Teixeira Alves
- José Rafael Oliveira Palmeira de Souza
- Friederich Nsietzsche Melo dos Santos

## 3. Estrutura do repositório

- `README.md`: este documento.
- `notebook.ipynb`: notebook do Google Colab com todo o projeto 

## 4. Dados

**Fonte:** dataset "Weather Prediction", com o clima diário de Seattle.

**Arquivo:** `seattle-weather.xls`.

**Período:** de 01/01/2012 a 31/12/2015, com 1461 dias.

**Colunas:**

| Coluna | Descrição | Faixa de valores | Média |
|---|---|---|---|
| `date` | Data do registro | 2012-01-01 a 2015-12-31 | - |
| `precipitation` | Precipitação (chuva) do dia | 0 a 55,9 | 3,03 |
| `temp_max` | Temperatura máxima do dia (°C) | -1,6 a 35,6 | 16,44 |
| `temp_min` | Temperatura mínima do dia (°C) | -7,1 a 18,3 | 8,23 |
| `wind` | Velocidade do vento | 0,4 a 9,5 | 3,24 |
| `weather` | Tipo de tempo do dia (categoria) | rain, sun, fog, drizzle, snow | - |

**Distribuição da coluna `weather`:** rain (641 dias), sun (640), fog (101), drizzle (53) e snow (26). 

**Variáveis usadas como entrada do modelo:** `precipitation`, `temp_max`, `temp_min` e `wind`.

**Variável prevista (alvo):** `temp_max` do dia seguinte ao fim da janela de 14 dias.

## 5. Ferramentas

- **Python:** linguagem do projeto.
- **Google Colab:** ambiente de execução do notebook (não requer GPU).
- **pandas e NumPy:** leitura e manipulação dos dados, criação das janelas e cálculo das métricas.
- **Matplotlib:** gráficos de análise e de resultados.
- **scikit-learn:** normalização dos dados com `MinMaxScaler`.
- **TensorFlow e Keras:** construção e treinamento da rede RNN.

## 6. Etapas do projeto

### 6.1 Preparação e exploração dos dados
O arquivo é lido com a coluna `date` convertida para data. Em seguida são verificados os valores nulos (nenhum), as estatísticas descritivas, a distribuição da coluna `weather` e o comportamento da temperatura máxima ao longo do tempo, que mostra quatro ciclos anuais bem definidos (verões quentes e invernos frios).

### 6.2 Normalização
Os dados são normalizados com `MinMaxScaler` (escala de 0 a 1). O normalizador é ajustado apenas com os dados de treino e depois aplicado ao restante. Isso evita o vazamento de informação do futuro para o treino, o que tornaria a avaliação otimista demais.

### 6.3 Janelas de entrada
Cada exemplo é uma janela de 14 dias consecutivos com as 4 variáveis de entrada (formato 14 x 4). O alvo de cada exemplo é a `temp_max` do dia seguinte à janela. Depois da criação das janelas, a previsão é convertida de volta para graus Celsius para o cálculo das métricas.

### 6.4 Divisão em treino, validação e teste
A divisão é cronológica, sem embaralhar, para que o modelo nunca seja treinado com dias posteriores aos que ele tenta prever.

| Conjunto | Proporção | Exemplos | Período do dia previsto |
|---|---|---|---|
| Treino | 70% | 1008 | 15/01/2012 a 18/10/2014 |
| Validação | 15% | 219 | 19/10/2014 a 25/05/2015 |
| Teste | 15% | 220 | 26/05/2015 a 31/12/2015 |

O conjunto de validação é usado durante o treino, para acompanhar o erro e decidir a parada antecipada. O conjunto de teste é usado apenas na avaliação final.

### 6.5 Baselines
Baselines são previsões simples usadas como régua: se a rede neural não for melhor que elas, não está agregando valor. Foram definidas duas:

- **Baseline 1 ("amanhã = hoje"):** a previsão é a temperatura máxima do último dia da janela.
- **Baseline 2 (média de 7 dias):** a previsão é a média da temperatura máxima dos últimos 7 dias da janela.

### 6.6 Modelo
Arquitetura da rede (Keras, `Sequential`):

| Camada | Configuração |
|---|---|
| Entrada | formato (14, 4): 14 dias e 4 variáveis |
| LSTM | 64 unidades |
| Dropout | taxa de 0,2 (reduz o ajuste excessivo ao treino) |
| Dense | 1 saída (temperatura máxima prevista) |

Configuração do treinamento:

- Otimizador: Adam
- Função de perda: MSE (erro quadrático médio); métrica acompanhada: MAE
- Tamanho do lote (batch size): 32
- Máximo de épocas: 50
- Parada antecipada (`EarlyStopping`): paciência de 5 épocas, restaurando os melhores pesos
- Semente fixa (42) no NumPy e no TensorFlow, para facilitar a reprodução

### 6.7 Avaliação
O modelo e as baselines são avaliados no conjunto de teste com as métricas abaixo, todas calculadas em graus Celsius:

- **MAE:** erro absoluto médio. Indica, em média, quantos graus a previsão erra.
- **RMSE:** raiz do erro quadrático médio. Penaliza mais os erros grandes.
- **R²:** proporção da variação da temperatura explicada pelo modelo (1 é o valor perfeito).
- **Acertos até 2 °C:** porcentagem de dias em que o erro absoluto foi de até 2 °C.

Além das métricas, são analisados o erro médio com sinal, a porcentagem de dias com erro acima de 5 °C e os 5 dias de maior erro.

## 7. Resultados

### 7.1 Comparação no conjunto de teste (220 dias)

| Modelo | MAE (°C) | RMSE (°C) | R² | Acertos até 2 °C |
|---|---|---|---|---|
| Baseline 1 (amanhã = hoje) | 2,27 | 2,95 | 0,87 | 52,27% (115 dias) |
| Baseline 2 (média de 7 dias) | 2,84 | 3,58 | 0,80 | 45,00% (99 dias) |
| **LSTM** | **2,22** | **2,75** | **0,88** | **55,91% (123 dias)** |

### 7.2 Leitura dos resultados

- A LSTM teve o melhor desempenho nas quatro métricas.
- **Contra a baseline 2:** o ganho é claro. O MAE é cerca de 22% menor (2,22 contra 2,84) e o RMSE cerca de 23% menor (2,75 contra 3,58).
- **Contra a baseline 1:** o ganho é real, mas modesto. O MAE é cerca de 2% menor (2,22 contra 2,27) e o RMSE cerca de 7% menor (2,75 contra 2,95). A LSTM acertou 8 dias a mais dentro da faixa de 2 °C (123 contra 115).
- A baseline 1 foi melhor que a baseline 2. A média de 7 dias reage devagar às mudanças, o que mostra que o dado mais recente carrega mais informação sobre o dia seguinte do que o histórico mais antigo.
- O RMSE melhorou mais que o MAE em relação à baseline 1, o que sugere que a LSTM evita parte dos grandes desvios, e não apenas melhora os erros pequenos.
- A temperatura de hoje já é um ótimo preditor da de amanhã, e a rede aprende algo além disso, mas pouco além.

### 7.3 Acertos e erros da LSTM

- 56% dos dias tiveram erro de até 2 °C.
- Apenas 8% dos dias tiveram erro acima de 5 °C.
- O erro médio com sinal foi de -0,15 °C, ou seja, o modelo não erra sistematicamente para o mesmo lado.
- A maior parte dos erros fica entre -4 e +3 °C, e os erros maiores se concentram do lado em que o modelo superestimou a temperatura, cerca de 9 °C.
- O modelo acompanha bem a tendência de queda da temperatura ao longo do outono, mas suaviza os extremos: nos dias mais quentes, acima de 30 °C, a previsão tende a ficar abaixo do real, e nos mais frios tende a ficar um pouco acima.

Os 5 dias de maior erro no teste:

| Data | Real (°C) | Previsto (°C) | Erro (°C) |
|---|---|---|---|
| 14/08/2015 | 18,3 | 27,6 | 9,3 |
| 10/07/2015 | 21,1 | 28,6 | 7,5 |
| 01/06/2015 | 16,1 | 22,8 | 6,7 |
| 18/07/2015 | 33,3 | 26,8 | -6,5 |
| 20/08/2015 | 22,8 | 29,2 | 6,4 |

Os cinco piores casos ocorreram entre junho e agosto de 2015, em mudanças bruscas de temperatura em relação aos dias anteriores. Quatro deles foram superestimações. Esse tipo de variação depende de fenômenos (como frentes frias e cobertura de nuvens) que não estão entre as variáveis disponíveis.

## 8. Limitações

- **Poucos dados:** apenas 4 anos de uma única cidade (Seattle). O modelo não foi testado em outros climas.
- **Poucas variáveis:** apenas chuva, temperaturas e vento. Faltam umidade, pressão atmosférica.
- **Previsão de curto prazo:** o modelo prevê somente o dia seguinte. O erro tende a crescer para prazos maiores.
- **Conjunto de teste curto:** 220 dias, de maio a dezembro de 2015. O desempenho de janeiro a maio não foi avaliado no teste.
- **Diferença pequena para a baseline 1:** com uma única execução e 220 dias de teste, não é possível afirmar que a vantagem é estatisticamente significativa.
- **Componente aleatório:** redes neurais têm elementos aleatórios, então os números podem variar um pouco entre execuções, mesmo com a semente fixa.
- **Dias extremos:** são raros no treino e tendem a ter erro maior.

## 9. Possíveis melhorias

- Repetir o treinamento com várias sementes aleatórias e comparar a média dos resultados.
- Testar a RNN simples (`SimpleRNN`) e a GRU, e comparar com a LSTM.
- Incluir variáveis como umidade, pressão atmosférica.
- Testar janelas de entrada diferentes (por exemplo, 7 e 30 dias).
- Avaliar previsões para mais de um dia à frente.
- Usar validação cruzada para séries temporais, para obter uma estimativa mais robusta do desempenho.

## 10. Instruções de execução

### Passo 1: baixar o dataset no Kaggle
1. Abra o link https://www.kaggle.com/code/syedali110/weather-prediction-using-rnn e baixe o dataset.
 
### Passo 2: conferir o nome do arquivo
O notebook espera o arquivo com o nome `seattle-weather.xls`. Se o arquivo baixado tiver outro nome ou extensão, renomeie-o para `seattle-weather.xls`.

### Passo 3: abrir o notebook no Google Colab
Abra o arquivo `notebook.ipynb` no Google Colab.

### Passo 4: executar
1. No menu, clique em **Ambiente de execução > Executar tudo**.
2. Quando a célula de upload pedir, clique em **Escolher arquivos** e selecione o `seattle-weather.xls`.
3. Aguarde a execução e veja se funcionou.

### Observações
- Execute as células em ordem, de cima para baixo, pois cada uma depende da anterior.
- Os resultados podem variar um pouco em relação aos desta documentação, por causa do componente aleatório do treinamento.

## 11. Declaração de uso de inteligência artificial

Foi utilizada inteligência artificial como apoio no tratamento dos dados do projeto, com o objetivo de garantir que tudo estivesse de acordo com o que foi solicitado.
- Montagem e organização foram feitas a mão.
- Foram feitas retiradas de dúvidas sobre como utilizar o dataset.
