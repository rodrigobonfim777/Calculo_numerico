# Como bisseção, Newton e secante encontram raízes?

1. **Implementação.** A bisseção divide ao meio um intervalo com mudança de sinal. Newton usa a tangente no ponto atual para calcular a próxima aproximação. A secante usa a reta que passa pelas duas aproximações mais recentes.
2. **Tabela de resultados.** Nos quatro testes com os valores iniciais sugeridos, os métodos chegaram às mesmas raízes, com resíduo inferior a 0,000001. A bisseção levou de 20 a 22 iterações, Newton de 3 a 4 e a secante de 5 a 7.
3. **Animações.** Os quadros acompanham o estreitamento do intervalo na bisseção e os saltos das aproximações em Newton e na secante. Um dos exemplos mostra Newton alternando entre dois pontos até atingir o limite de 100 iterações.
4. **Análise das falhas.** O ponto inicial pode levar a outra raiz, como a raiz negativa de $x^2-2$. Uma derivada nula impede o próximo passo de Newton. Na secante, duas aproximações com o mesmo valor da função causam divisão por zero. O painel final permite variar a função, a tolerância e os pontos iniciais para reproduzir esses comportamentos.
