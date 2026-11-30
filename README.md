# Previs-o-de-Tempo-Seatlle-2012-2016

## Gráficos

### 1. Temperatura máxima diária (2012-2015)
![Temperatura máxima diária](imagens/01_temperatura_diaria.png)

Série completa usada no projeto. Há quatro ciclos anuais bem definidos: picos de 30 a 35 °C entre julho e agosto e mínimas próximas de 0 °C (com um valor abaixo de zero) entre dezembro e fevereiro. Essa sazonalidade forte ajuda a explicar por que as baselines simples já têm bom desempenho.

### 2. Curva de aprendizado
![Curva de aprendizado](imagens/02_curva_aprendizado.png)

Compara o erro (MSE) de treino e de validação a cada época. Serve para verificar se o modelo aprendeu sem apenas decorar o treino, o que apareceria como erro de treino caindo enquanto o de validação sobe.

### 3. Real versus previsto no conjunto de teste
![Real versus previsto](imagens/03_real_vs_previsto.png)

Temperatura real e prevista pela LSTM ao longo dos 220 dias de teste. O modelo acompanha bem a tendência de queda da temperatura, mas a curva prevista é mais suave que a real: nos picos (por volta do dia 50, com cerca de 35 °C reais) e nas quedas bruscas (por volta do dia 190, com cerca de 2 °C reais) a previsão fica mais próxima da média.

### 4. Distribuição do erro
![Distribuição do erro](imagens/04_distribuicao_erro.png)

Histograma do erro (previsto menos real). A maior parte dos dias tem erro entre -4 e +3 °C, concentrada em torno de zero. A cauda à direita, que chega a cerca de 9 °C, representa os dias em que o modelo superestimou a temperatura.

### 5. Real x previsto (dispersão)
![Real x previsto](imagens/05_real_x_previsto.png)

Cada ponto é um dia, e a linha vermelha representa o acerto perfeito. Os pontos seguem a linha, com dispersão moderada. Há um padrão de regressão à média: nos dias mais quentes (acima de 30 °C) a previsão tende a ficar abaixo do real, e nos mais frios tende a ficar um pouco acima.
