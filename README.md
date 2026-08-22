# 🌱 Plant Disease Diagnosis — Visão Computacional + RAG + LLM

Sistema integrado para diagnóstico automático de doenças foliares em plantas, combinando um classificador de imagens baseado em EfficientNet-B0 com um pipeline de Geração Aumentada por Recuperação (RAG) e o modelo de linguagem Qwen2.5-7B.

Dado uma foto de uma folha, o sistema identifica a doença, consulta uma base de conhecimento agronômico verificado e gera um diagnóstico estruturado em português — incluindo causas, tratamento e prevenção. Quando a confiança do classificador é baixa, o sistema abstém-se de gerar recomendações e solicita uma nova imagem ao usuário.

---

## 🗺️ Como funciona

```
Foto da folha
     │
     ▼
[EfficientNet-B0]  ←  pré-treinado em PlantVillage (38 classes)
     │                 fine-tuned em PlantDoc (28 classes)
     ▼
(doença, confiança)
     │
     ├── confiança < 0.75  →  ⚠️ Abster (solicitar nova foto)
     │
     └── confiança ≥ 0.75
              │
              ▼
        [FAISS + RAG]  ←  27 documentos agronômicos (EMBRAPA/FAO)
              │
              ▼
         [Qwen2.5-7B]
              │
              ▼
     Diagnóstico em português
     (doença · causas · tratamento · prevenção · urgência)
```

---

## 📁 Estrutura do Repositório

```
plant-disease-diagnosis/
│
├── plant_disease_unified.ipynb     # Notebook principal (Colab)
│                                   # Contém: download → treino →
│                                   # RAG → pipeline → testes
│
├── knowledge_base/                 # Base de conhecimento para o RAG
│   ├── Apple_Scab_Leaf.md
│   ├── Apple_leaf.md
│   ├── Apple_rust_leaf.md
│   ├── Bell_pepper_leaf.md
│   ├── Bell_pepper_leaf_spot.md
│   ├── Blueberry_leaf.md
│   ├── Cherry_leaf.md
│   ├── Corn_Gray_leaf_spot.md
│   ├── Corn_leaf_blight.md
│   ├── Corn_rust_leaf.md
│   ├── Peach_leaf.md
│   ├── Potato_leaf_early_blight.md
│   ├── Potato_leaf_late_blight.md
│   ├── Raspberry_leaf.md
│   ├── Soyabean_leaf.md
│   ├── Squash_Powdery_mildew_leaf.md
│   ├── Strawberry_leaf.md
│   ├── Tomato_Early_blight_leaf.md
│   ├── Tomato_Septoria_leaf_spot.md
│   ├── Tomato_leaf.md
│   ├── Tomato_leaf_bacterial_spot.md
│   ├── Tomato_leaf_late_blight.md
│   ├── Tomato_leaf_mosaic_virus.md
│   ├── Tomato_leaf_yellow_virus.md
│   ├── Tomato_mold_leaf.md
│   ├── Tomato_two_spotted_spider_mites_leaf.md
│   ├── grape_leaf.md
│   └── grape_leaf_black_rot.md
│
├── test_images/                    # Imagens usadas na avaliação qualitativa
│   ├── corn_rust/
│   │   ├── Test1-CornRust.jpg      # Acerto: confiança 85%
│   │   ├── Test2-CornRust.jpg      # Acerto: confiança 85%
│   │   └── Test3-CornRust.jpg      # Acerto: confiança 85%
│   ├── corn_healthy/
│   │   └── Test1-CornHealthy.jpg   # Abstenção correta
│   ├── strawberry/
│   │   ├── Test1-Strawberryleaf-Disease.jpg   # Abstenção (conf. 11.9%)
│   │   ├── Test2-Strawberryleaf-Disease.jpg   # Abstenção (conf. 14.9%)
│   │   ├── Test3-Strawberryleaf-Healthy.jpg   # Abstenção (conf. 52.2%)
│   │   └── Test4-Strawberryleaf-Healthy.jpg   # Abstenção (conf. 15.6%)
│   └── spider_mites/
│       ├── Test-1-Tomato two spotted spider mites.jpg  # Abstenção (conf. 47.7%)
│       ├── Test-2-Tomato two spotted spider mites.jpg  # Abstenção (conf. 36.2%)
│       └── Test-3-Tomato two spotted spider mites.jpg  # Abstenção (conf. 19.4%)
│
└── README.md
```

---

## 📦 Datasets utilizados

| Dataset | Uso | Classes | Imagens | Fonte |
|---------|-----|---------|---------|-------|
| PlantVillage | Pré-treino | 38 | 54.306 | [Kaggle](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset) |
| PlantDoc | Fine-tuning + teste | 28 | 2.598 | [Kaggle](https://www.kaggle.com/datasets/nirmalsankalana/plantdoc-dataset) |

Os datasets **não estão incluídos** neste repositório. O notebook baixa automaticamente via Kaggle CLI.

---

## ⚙️ Como executar

1. Abrir `plant_disease_unified.ipynb` no [Google Colab](https://colab.research.google.com)
2. Ativar GPU: `Runtime → Change runtime type → T4 GPU`
3. Fazer upload do `kaggle.json` quando solicitado
4. Subir a pasta `knowledge_base/` no Google Drive em:
   ```
   MyDrive/plant_disease_diagnosis/knowledge_base.zip
   ```
5. Executar as células em ordem — o notebook detecta automaticamente se o modelo já foi treinado e pula o treino se existir checkpoint salvo no Drive

---

## 🔑 Credenciais necessárias

- **Kaggle API token**: para download dos datasets ([gerar aqui](https://www.kaggle.com/settings/account))
- **HuggingFace token**: para acessar o Qwen2.5-7B ([gerar aqui](https://huggingface.co/settings/tokens))

---

## 📊 Resultados

| Métrica | Valor |
|---------|-------|
| Acurácia (test set) | 45,63% |
| F1-macro | 42,43% |
| F1-ponderado | 44,00% |

**Destaques por classe:**

| Classe | F1 |
|--------|----|
| Corn rust leaf | 0,95 |
| Squash Powdery mildew | 0,91 |
| Tomato two spotted spider mites | 0,00 |

O F1-macro de 42,4% é compatível com o estado da arte para modelos leves no PlantDoc — um benchmark reconhecidamente difícil por conter imagens ruidosas coletadas em condições reais de campo.

---

## 🛡️ Abstenção

O sistema recusa emitir diagnóstico quando a confiança do classificador está abaixo de 75%. Nos testes com imagens externas:

- ✅ **3/3 acertos** em imagens de ferrugem do milho (conf. média: 85%)
- ⚠️ **Abstenção correta** em folha de milho saudável
- ⚠️ **Abstenção em 100%** das imagens de *Strawberry leaf disease* (conf. 11–52%)
- ⚠️ **Abstenção em 100%** das imagens de *Spider mites* (conf. 19–47%) — classe com F1=0.00 no test set
