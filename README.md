## Redução de Dimensionalidade em Imagens

#### 1. Objetivo
    - Imagens de alta resolução possuem muitos pixels, gerando grandes matrizes de dados, dificultando o processamento
    - Redes neurais com muitas entradas tendem a se ajustar demais aos dados de treinamento (Overfitting), prejudicando a generalização
    - Reduzir a dimensionalidade pode destacar as características mais importantes da imagem, ignorando ruídos.

#### 2. Processo
    - Redimensionamento de Imagens: Reduzir o tamanho das imagens, p. ex. de 1024x1024 para 128x128 pixels, mantendo a proporção
    - Conversão para Escala de Cinza: Diminuir de 3 canais de cores (RGB) para 1 canal (escala de cinza), o que reduz a dimensionalidade sem perder características visuais
    
#### 3. Resultado Prático
    - Imagens com menor dimensionalidade permitem redes neurais mais compactas e rápidas, reduzindo o custo de treinamento
    - Técnicas de redução precisam equilibrar a diminuição do tamanho com a manutenção das informações relevantes 
    - Usar redução de dimensionalidade é uma boa prática para pipelines de pré-processamento.
