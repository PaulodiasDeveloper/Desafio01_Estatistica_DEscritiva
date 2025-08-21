# Desafio da aula de EStatística descritiva para ciência de dadods


## Análise Estatística dos Grupos de Equipamentos

Para responder à solicitação do cliente, a análise do arquivo **`desafio.ipynb`** foi realizada, e os resultados da estatística descritiva dos três grupos de equipamentos são apresentados abaixo.

---

## Análise do Grupo 1

### Medidas de Posição
- **Média:** 0.754  
- **Mediana:** 0.0  
- **1º Quartil:** 0.0  
- **3º Quartil:** 0.0  
- **Moda:** 0.0  

### Medidas de Dispersão
- **Amplitude:** 38  
- **Variância:** 24.108  
- **Desvio Padrão:** 4.910  
- **Coeficiente de Variação:** 6.510  

### Análise Adicional
- O histograma do Grupo 1 mostra que os valores de consumo se concentram em 0, com alguns picos de consumo mais altos.  
- O `describe()` do pandas confirma que 75% dos dados estão em 0, e a média de 0.754 é puxada para cima pelos picos de consumo.  

---

## Análise do Grupo 2

### Medidas de Posição
- **Média:** 1.137  
- **Mediana:** 0.0  
- **1º Quartil:** 0.0  
- **3º Quartil:** 1.0  
- **Moda:** 0.0  

### Medidas de Dispersão
- **Amplitude:** 40  
- **Variância:** 26.697  
- **Desvio Padrão:** 5.167  
- **Coeficiente de Variação:** 4.545  

### Análise Adicional
- O histograma do Grupo 2, assim como o do Grupo 1, exibe uma concentração de valores no consumo 0, com alguns valores de pico mais altos.  
- O `describe()` do pandas revela que 50% dos dados estão em 0, e a média é significativamente maior do que o consumo típico.  

---

## Análise do Grupo 3

### Medidas de Posição
- **Média:** 6.006  
- **Mediana:** 0.0  
- **1º Quartil:** 0.0  
- **3º Quartil:** 17.0  
- **Moda:** 0.0  

### Medidas de Dispersão
- **Amplitude:** 19  
- **Variância:** 69.385  
- **Desvio Padrão:** 8.330  
- **Coeficiente de Variação:** 1.387  

### Análise Adicional
- O histograma do Grupo 3 mostra um padrão diferente, com valores distribuídos em uma faixa mais ampla, embora o valor 0 ainda seja o mais frequente.  
- O `describe()` indica que 50% dos dados estão em 0 e 75% dos dados em 17, com média de 6.006.  

---

## Respostas às Perguntas do Cliente

**a) Qual grupo de aparelhos apresenta maior média de consumo energético?**  
➡ O **Grupo 3**, com média de 6.006 (comparado a 0.754 do Grupo 1 e 1.137 do Grupo 2).  

**b) Qual grupo apresenta maior coeficiente de variação?**  
➡ O **Grupo 1**, com coeficiente de 6.510, indicando grande variabilidade no consumo.  

**c) Qual grupo apresenta maior amplitude de energia?**  
➡ O **Grupo 2**, com amplitude de 40, representando a maior faixa de consumo observada.  

**d) Qual grupo permanece mais tempo desligado (sem consumir energia)? Como chegou a essa conclusão?**  
➡ O **Grupo 1**.  
- A moda e a mediana são 0, mostrando que o consumo mais frequente é zero.  
- 75% dos dados estão em 0 (3º quartil = 0), reforçando que a maior parte do tempo está desligado.  
- O Grupo 2 também tem moda 0, mas 25% do tempo consome energia (3º quartil = 1).  
- O Grupo 3, apesar de ter moda e mediana em 0, apresenta 3º quartil = 17, o que indica mais tempo em consumo maior que zero.  
