# Classificação de Patologias Gastrointestinais com CNNs

Este repositório contém a implementação experimental do meu Trabalho de Conclusão
de Curso em Ciência da Computação (UFCG), que avalia o desempenho de redes
neurais convolucionais na classificação de imagens endoscópicas.

## 📌 Dataset
- Kvasir v2
- 8.000 imagens endoscópicas
- 8 classes balanceadas
- Imagens anotadas por especialistas

## 🧠 Modelos avaliados
- SqueezeNet1_1
- EfficientNetB0
- MobileNetV3-Small

## ⚙️ Metodologia
- Transfer learning com pesos do ImageNet
- Treinamento em duas etapas (classificador + fine-tuning)
- Data augmentation no conjunto de treino
- Avaliação com acurácia, precisão, recall, F1-score e matriz de confusão

## 📊 Principais resultados
- Acurácia máxima: **89,25%**, obtida pelo modelo **SqueezeNet1_1**, apresentando o melhor desempenho entre os modelos avaliados
- Bom equilíbrio entre desempenho e custo computacional
- Maior dificuldade em classes visualmente semelhantes

## 📁 Estrutura do repositório
- `kvasir-v2-ajustes.ipynb` → notebook principal do experimento
- `README.md` → documentação do projeto

## 📚 Referências
SANTOS, Ana Paula Lima dos. *Análise do desempenho de redes neurais convolucionais
na detecção de patologias gastrointestinais em imagens endoscópicas*. UFCG, 2025.
