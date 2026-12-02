
# Cálculo Numérico

## 1. Como as aproximações afetam a pressão e a vazão?

**A · Arredondamento e truncamento.** O exercício representa três números com zero a quatro casas decimais e calcula os erros absoluto, relativo e percentual. Para 0,00498765, por exemplo, arredondar para duas casas produz zero. A diferença absoluta é pequena, mas corresponde a 100% do valor original.

**B · Pressão arterial.** As dez leituras têm média de 121,12 mmHg. Arredondar cada leitura para o inteiro mais próximo leva a média a 121,1 mmHg. Truncar todas as leituras reduz a média a 120,7 mmHg, porque cada parte decimal descartada diminui a medida ou a mantém igual. Os gráficos mostram como isso altera a distribuição das pressões.

**C · Vazão em um tubo.** O cálculo usa a lei de Poiseuille para investigar como a precisão dos dados de entrada afeta a vazão. A diferença de pressão entra linearmente na fórmula, enquanto o raio aparece elevado à quarta potência. Assim, um erro de 1% para mais no raio aumenta a vazão calculada em cerca de 4,06%, mantendo os outros dados fixos.

**D · Nanocateter.** Para um raio de referência de 50 nm, o exercício compara cálculos em precisão simples e dupla. Quando a variação do raio é muito pequena, subtrair duas vazões quase iguais pode apagar algarismos significativos. O trecho final discute também se as hipóteses físicas do modelo continuam adequadas nessa escala.

**E · Síntese visual.** A animação percorre raios de 45 a 55 nm. Ao passar de 50 para 55 nm, a seção do tubo cresce e a vazão aumenta cerca de 46%, conforme a curva à direita.

![Seção do nanocateter e curva de vazão para raios de 45 a 55 nm](assets/vazao.gif)

## 2. Quando a simulação de escoamento perde estabilidade?

1. **Limite do passo de tempo.** A simulação divide a distância de 0,01 m entre duas placas em 20 intervalos. Para esse espaçamento e a viscosidade adotada, o maior passo estável é 0,00125 s.
2. **Detecção de overflow.** Com passo de 0,001 s, a simulação completa 2.000 iterações nas duas precisões. Com 0,002 s, o cálculo ultrapassa a faixa numérica no passo 121 em precisão simples (0,242 s) e no passo 917 em precisão dupla (1,834 s).
3. **Interpretação física.** Uma placa começa a se mover e a velocidade se difunde pelo fluido. No caso instável, a velocidade calculada cresce além da velocidade da própria placa. O gráfico ampliado mostra que o desvio começa antes do overflow.
4. **Capacidade de representação.** A precisão dupla comporta números maiores e, por isso, registra a falha mais tarde. A instabilidade começa nas duas precisões porque ambas usam o mesmo passo excessivo.
5. **Refinamento da malha.** O limite temporal é proporcional ao quadrado da distância entre pontos. Reduzir essa distância à metade exige reduzir o passo máximo a um quarto.
6. **Perfil final.** A solução estacionária prevê uma variação linear da velocidade entre as placas. Comparar o perfil calculado com essa reta permite avaliar quanto o escoamento já se aproximou do equilíbrio.

![Velocidade máxima para dois passos de tempo em precisão simples e dupla](assets/estabilidade.png)

## 3. Como bisseção, Newton e secante encontram raízes?

1. **Implementação.** A bisseção divide ao meio um intervalo com mudança de sinal. Newton usa a tangente no ponto atual para calcular a próxima aproximação. A secante usa a reta que passa pelas duas aproximações mais recentes.
2. **Tabela de resultados.** Nos quatro testes com os valores iniciais sugeridos, os métodos chegaram às mesmas raízes, com resíduo inferior a 0,000001. A bisseção levou de 20 a 22 iterações, Newton de 3 a 4 e a secante de 5 a 7.
3. **Animações.** Os quadros acompanham o estreitamento do intervalo na bisseção e os saltos das aproximações em Newton e na secante. Um dos exemplos mostra Newton alternando entre dois pontos até atingir o limite de 100 iterações.
4. **Análise das falhas.** O ponto inicial pode levar a outra raiz, como a raiz negativa de $x^2-2$. Uma derivada nula impede o próximo passo de Newton. Na secante, duas aproximações com o mesmo valor da função causam divisão por zero. O painel final permite variar a função, a tolerância e os pontos iniciais para reproduzir esses comportamentos.

## 4. Eliminação de Gauss passo a passo

1. **Sistema inicial.** A animação parte das equações $x+y+z=6$, $2x+3y+z=11$ e $x+2y+3z=14$.
2. **Eliminar x.** Subtrair duas vezes a primeira linha da segunda produz $y-z=-1$. Subtrair a primeira linha da terceira produz $y+2z=8$. Cada operação inclui o termo do lado direito da igualdade.
3. **Eliminar y.** Subtrair as duas equações obtidas deixa $3z=9$ na última linha. Nesse ponto, o sistema já pode ser resolvido de baixo para cima.
4. **Recuperar e conferir a solução.** Da última linha vem $z=3$. A segunda dá $y=2$ e a primeira dá $x=1$. O código reúne os quadros em um GIF e verifica que a solução satisfaz as três equações originais.

## 5. Eliminação de Gauss sem pivoteamento

**Primeiro sistema.** A eliminação mantém a ordem das linhas e zera os coeficientes abaixo de cada pivô. A substituição regressiva no sistema triangular fornece $(2, 3, -1)$.

**Sistema de temperaturas.** Aplicar o mesmo procedimento às três incógnitas térmicas fornece $(5, 5, 5)$. A atividade confere os dois resultados com a função `numpy.linalg.solve`.

## 6. Iteração de Gauss–Seidel

**Atualização das incógnitas.** A partir de valores iniciais, calcula-se a primeira incógnita pela primeira equação. A segunda equação já usa esse valor atualizado. Ao chegar à terceira, os dois primeiros valores da rodada estão disponíveis.

**Iterações seguintes.** A última estimativa de cada incógnita serve de ponto de partida para a próxima rodada. Quando o método converge, essas atualizações sucessivas se aproximam da solução do sistema.

## 7. Como construir e testar o polinômio de Lagrange?

1. **Seções 1–3 · Dados e nós.** Cada medição fornece um par de coordenadas. Para $m$ posições distintas, existe um único polinômio de grau até $m-1$ que passa por todos os pares. Estimar entre os nós é interpolar. Estimar fora do intervalo medido é extrapolar.
2. **Seções 4–6 · Construção e verificação.** No primeiro conjunto, o polinômio encontrado é $P(x)=(x-1)^2$. O grupo substitui as coordenadas dos nós na expressão, calcula valores intermediários e compara os resultados de Python, GeoGebra e WolframAlpha.
3. **Seções 7–8 · Alteração de uma medição.** No segundo conjunto, mudar a leitura em $x=2$ de 2,7 para 3,2 altera a estimativa em $x=1,5$ de 2,3125 para aproximadamente 2,5938. Como um único polinômio cobre todo o intervalo, a alteração também afeta estimativas afastadas da leitura modificada.
4. **Seção 9 · Oscilações nas bordas.** No exemplo da função de Runge, aumentar de 5 para 9 e depois para 15 nós igualmente espaçados eleva o erro máximo de cerca de 0,44 para 1,05 e 7,2. As maiores oscilações aparecem perto das extremidades.
5. **Seções 10–11 · Medições com ruído.** A interpolação reproduz inclusive o erro de uma leitura. A regressão estima a tendência do conjunto. O grupo identifica a estimativa de temperatura entre sensores como aplicação da interpolação quando há poucos pontos e o ruído é baixo.

## 8. Como estimar a temperatura entre sensores?

**Modelo e medida do erro.** Uma barra de 6 m recebe calor no interior e tem as extremidades mantidas a 18 °C e 20,4 °C. O perfil analítico fornece a temperatura de referência em 2.001 posições. Assim, é possível medir o erro entre sensores, inclusive nos pontos em que as curvas parecem coincidir no gráfico.

**Etapa 1 · Leituras exatas.** Com sete sensores igualmente espaçados, o erro máximo de Lagrange é aproximadamente 0,000085 °C. Para a spline cúbica natural, que usa um polinômio por trecho, é cerca de 0,000506 °C. Já com quatro sensores, a spline apresenta menor erro quadrático médio.

**Etapa 2 · Posição dos sensores.** O experimento compara sensores igualmente espaçados com nós de Chebyshev–Lobatto, que concentram medições perto das extremidades. Essa distribuição ajuda a controlar as oscilações do polinômio global nas bordas.

**Etapa 3 · Custo e estabilidade.** Variando de 4 a 40 sensores, o estudo registra o tempo de construção, o tempo de avaliação e os erros. Com muitos nós equiespaçados, o erro de Lagrange pode voltar a crescer por efeito do arredondamento, mesmo com leituras exatas.

**Etapa 4 · Ruído de medição.** O experimento acrescenta ruído com desvio padrão de 0,15 °C aos sensores internos e repete cada cenário 30 vezes, com 7, 17 e 33 sensores. O polinômio global com muitos pontos equiespaçados pode amplificar as perturbações. Para essas leituras, o estudo recomenda uma spline de suavização, que permite pequenos desvios em relação a cada medida e dá peso maior às temperaturas conhecidas das extremidades.
