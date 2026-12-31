# pokemon-type-classifier
A project that focuses on developing a model using Transfer Learning to predict the type of a Pokemon

## Estrutura do repositório

```text
pokemon-type-classifier/
├── data/
│   ├── raw/            # dataset original do Kaggle (fora do Git)
│   └── processed/      # splits treino/val/teste gerados por script
├── models/             # checkpoints e modelo final (fora do Git)
├── outputs/            # gráficos de treino, matriz de confusão e métricas
├── src/
│   ├── prepare_data.py # prepara/organiza e cria os splits
│   ├── dataset.py      # leitura das imagens e transforms
│   ├── model.py        # modelo base + cabeçalho de Transfer Learning
│   ├── train.py        # treino e validação
│   ├── evaluate.py     # métricas e visualização de erros
│   └── predict.py      # inferência reutilizável em uma imagem
├── app/
│   └── main.py         # interface local (subir imagem do PC e ver previsão)
├── requirements.txt
└── README.md
```

## Fluxo do projeto

`data/raw/` → `src/prepare_data.py` → `data/processed/` → `src/train.py` → `models/` → `src/evaluate.py` (`outputs/`) e `app/main.py` (`src/predict.py`).

## Aviso sobre `.gitignore`

Antes de baixar o dataset do Kaggle ou salvar pesos de modelo, adicione ao `.gitignore` as entradas abaixo para evitar arquivos grandes no Git:

```gitignore
# Se quiser manter os .gitkeep versionados:
data/raw/*
!data/raw/.gitkeep
data/processed/*
!data/processed/.gitkeep
models/*
!models/.gitkeep
outputs/*
!outputs/.gitkeep

# Pesos de modelo
*.pt
*.pth
*.keras
*.h5
```
