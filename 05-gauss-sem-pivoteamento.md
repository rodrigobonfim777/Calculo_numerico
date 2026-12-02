# Eliminação de Gauss sem pivoteamento

**Primeiro sistema.** A eliminação mantém a ordem das linhas e zera os coeficientes abaixo de cada pivô. A substituição regressiva no sistema triangular fornece $(2, 3, -1)$.

**Sistema de temperaturas.** Aplicar o mesmo procedimento às três incógnitas térmicas fornece $(5, 5, 5)$. A atividade confere os dois resultados com a função `numpy.linalg.solve`.
