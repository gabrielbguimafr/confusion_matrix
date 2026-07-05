# Classificação de Dígitos MNIST com CNN

Este projeto implementa uma Rede Neural Convencional (CNN) utilizando TensorFlow/Keras para classificar dígitos manuscritos do dataset MNIST. O notebook abrange o ciclo completo de ciência de dados, desde a preparação dos dados até a avaliação detalhada do modelo.

## Estrutura do Projeto

1.  **Carregamento e Pré-processamento**: Importação do dataset MNIST, normalização dos pixels (escala 0-1) e reshape das imagens para o formato esperado pela CNN (28x28x1).
2.  **Arquitetura do Modelo**: 
    *   3 camadas de Convolução (Conv2D) para extração de características.
    *   Camadas de Pooling (MaxPooling2D) para redução de dimensionalidade.
    *   Camadas densas (Dense) para a classificação final com ativação Softmax.
3.  **Treinamento**: Utilização do otimizador Adam e perda `sparse_categorical_crossentropy`.
4.  **Avaliação de Performance**:
    *   **Matriz de Confusão**: Visualização de erros e acertos por classe.
    *   **Relatório de Métricas**: Cálculo individual por classe de Acurácia, Precisão, Sensibilidade (Recall), Especificidade e F1-Score.
    *   **Curva ROC**: Análise da taxa de verdadeiros positivos vs. falsos positivos para cada dígito.

## 📊 Métricas Avaliadas

O modelo extrai os seguintes indicadores a partir da matriz de confusão:
- **Acurácia**: Proporção global de acertos.
- **Precisão**: Capacidade do modelo de não classificar uma amostra negativa como positiva.
- **Sensibilidade (Recall)**: Capacidade do modelo de encontrar todas as amostras positivas.
- **F1-Score**: Média harmônica entre precisão e sensibilidade.
- **Especificidade**: Capacidade de identificar corretamente os negativos.

## 🛠️ Tecnologias Utilizadas

- Python
- TensorFlow / Keras
- Matplotlib / Seaborn
- Scikit-learn
- Pandas / NumPy
