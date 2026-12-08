# Proyecto 3 — Minería de Datos · Grupo Innova

Clasificación multiclase del **tipo de delito** (`delito_cod`) a partir de estadísticas policiales de Costa Rica
(dataset `data_process.csv`, resultado del Workshop 4).

## Integrantes y fases
| Fase | Responsable |
|---|---|
| 1. Análisis Exploratorio de Datos (EDA) | Juan Daniel |
| 2. Preparación de datos y Modelo 1 (Regresión Logística) | Ryan |
| 3. Modelo 2 (Random Forest) | John |
| 4. Evaluación y negocio | Emily |

## Estructura del repositorio
```
.
├── notebooks/
│   └── Proyecto3_GrupoInnova.ipynb    # Notebook principal (EDA, modelos, evaluación)
├── reports/
│   └── figures/                       # Gráficos exportados del EDA
│       ├── grafico_balance.png
│       ├── grafico_boxplots.png
│       └── grafico_correlacion.png
├── docs/
│   └── Enunciado_Proyecto3_Mineria_de_Datos.pdf
├── data/
│   └── data_process.csv               # Dataset procesado (Workshop 4)
├── requirements.txt
└── README.md
```

## Datos
El dataset está en `data/data_process.csv`. El notebook también puede descargarlo desde:
`https://raw.githubusercontent.com/JohnArayaE/lab4-mineria-datos/main/data_process.csv`

## Cómo ejecutar
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Proyecto3_GrupoInnova.ipynb
```

## Resultados principales
| Modelo | Exactitud (Test) | F1 macro (Test) |
|---|---|---|
| Regresión Logística | 0.51 | 0.49 |
| Random Forest | 0.59 | 0.57 |
