# Cálculo Numérico

Oito atividades sobre erros de aproximação, estabilidade, sistemas lineares e interpolação, com aplicações em escoamento e transferência de calor.

| Atividade | O que foi estudado | Material |
|---|---|---|
| 1 · Erros numéricos | Efeito do arredondamento e do truncamento sobre medidas de pressão e cálculos de vazão. | [Notebook](https://github.com/rodrigobonfim777/Calculo_numerico/blob/main/Atividade_1_CN.ipynb) |
| 2 · Estabilidade | Na simulação de difusão de velocidade, o passo de 0,001 s é estável. Com 0,002 s, os erros crescem até ocorrer overflow. | [Notebook](https://github.com/rodrigobonfim777/Calculo_numerico/blob/main/calculo_numerico_atividade2_.ipynb) |
| 3 · Exercício no Mathcha | O enunciado está no documento interativo. | [Abrir no Mathcha](https://www.mathcha.io/editor/EllWMs30i4QCVrgZ3jHyWQ73HzL53p2H8Zp34?embedded=true) |
| 4 · Eliminação de Gauss | Animação passo a passo da resolução de um sistema de três equações. | [Gerar o GIF no Colab](https://colab.research.google.com/drive/1EocDVwkVJQf5VUNYGunWKnqd-yqmvJ0I?usp=sharing) |
| 5 · Gauss sem pivoteamento | A eliminação e a substituição regressiva dão $(2, 3, -1)$ no primeiro sistema e temperaturas $(5, 5, 5)$ no segundo. | Código em Python com conferência por `numpy.linalg.solve` |
| 6 · Gauss–Seidel | Resolução iterativa de sistemas lineares, usando cada valor recém-calculado na mesma iteração. | `Gauss2.pdf` |
| 7 · Polinômio de Lagrange | Construção do polinômio interpolador e análise do efeito de alterar um dos dados. | [Notebook](https://github.com/enzokai1/Calculo-Numerico/blob/main/PolinomioLagrange_Enzo_Kai_Rodrigo_Bonfim.ipynb) |
| 8 · Erros de interpolação | Reconstrução da temperatura de uma barra de 6 m com Lagrange e splines. Com sete sensores exatos e equiespaçados, Lagrange apresentou erro máximo de cerca de 0,000085 °C. | [Notebook](https://github.com/rodrigobonfim777/Calculo_numerico/blob/main/Tarefa_Interpolacao_Erros_Resolvida_Colab.ipynb) |

### Como o raio afeta a vazão?

No nanocateter da atividade 1, a vazão é proporcional à quarta potência do raio. Aumentar o raio de 50 para 55 nm (+10%) eleva a vazão em cerca de 46%.

![Animação da seção do nanocateter e da curva de vazão para raios de 45 a 55 nm](assets/vazao.gif)

### Quando a simulação perde estabilidade?

Na atividade 2, o maior passo de tempo estável é 0,00125 s. Os gráficos mostram a evolução da velocidade máxima e ampliam os primeiros 0,3 s para destacar quando as curvas começam a divergir.

![Velocidade máxima em escala logarítmica para dois passos de tempo, em precisão simples e dupla](assets/estabilidade.png)
