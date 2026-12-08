# Proyecto 3 — Minería de Datos · Grupo Innova

Clasificación multiclase del **tipo de delito** (`delito_cod`) a partir de las estadísticas policiales del OIJ 2025
(dataset `data_process.csv`, resultado del Workshop 4). Se implementan y comparan dos modelos supervisados
(Regresión Logística y Random Forest) y los resultados se traducen en recomendaciones para la junta directiva de
Grupo Innova S.A.

Universidad Técnica Nacional, Sede Regional de San Carlos · Curso: Minería de Datos · Profesor: Freddy Rocha Boza

## Integrantes y fases
| Fase | Responsable |
|---|---|
| 1. Análisis Exploratorio de Datos (EDA) | Juan Daniel Gómez Cubillo |
| 2. Preparación de datos y Modelo 1 (Regresión Logística) | Ryan Eliecer Vega Solano |
| 3. Modelo 2 (Random Forest) e importancia de variables | John Alejandro Araya Echeverría |
| 4. Evaluación comparativa, selección del modelo y negocio | Emily Zúñiga Solano |

## Enlaces
- **Notebook en Google Colab:** https://colab.research.google.com/drive/12w65TYk31AH1ydrD0G3v-Aug7psnyB_a
- **Repositorio del Workshop 4 (limpieza inicial de los datos):** https://github.com/JohnArayaE/lab4-mineria-datos
- **Tablero de tareas (Trello):** https://trello.com/b/HrmnNVrI

## Estructura del repositorio
```
.
├── notebooks/
│   └── Proyecto3_GrupoInnova.ipynb              # Notebook principal (EDA, modelos, evaluación y negocio)
├── reports/
│   └── figures/                                 # Gráficos exportados del notebook
│       ├── grafico_balance.png                  # Distribución de la variable objetivo
│       ├── grafico_boxplots.png                 # Valores atípicos
│       ├── grafico_correlacion.png              # Matriz de correlación
│       ├── grafico_confusion.png                # Matrices de confusión de los dos modelos
│       ├── grafico_roc.png                      # Curvas ROC por clase
│       └── grafico_recall.png                   # Recall por tipo de delito
├── docs/
│   ├── Enunciado_Proyecto3_Mineria_de_Datos.pdf
│   └── Proyecto3_Mineria_ML_Emily_Ryan_John_Juanda.docx   # Documento final del proyecto
├── data/
│   └── data_process.csv                         # Dataset procesado (Workshop 4)
├── requirements.txt
└── README.md
```

## Datos
El dataset está en `data/data_process.csv`: 39 382 delitos y 24 columnas numéricas, ya codificadas y estandarizadas
en el Workshop 4. El notebook también puede descargarlo directamente desde:
`https://raw.githubusercontent.com/JohnArayaE/lab4-mineria-datos/main/data_process.csv`

Variable objetivo: `delito_cod`, con 6 clases desbalanceadas (hurto 32 %, asalto 24 %, robo 17 %,
robo de vehículo 13 %, tacha de vehículo 11 % y homicidio 2,5 %).

## Cómo ejecutar
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Proyecto3_GrupoInnova.ipynb
```
También se puede abrir en Google Colab (Archivo → Subir cuaderno) y ejecutar las celdas en orden.
Todo el proceso usa la semilla `SEED = 42`, así que los resultados son reproducibles.

## Metodología
1. **EDA:** se excluyeron `subdelito_cod` (fuga de información), `canton_cod` (r = 0,998 con distrito) y
   `subvictima_cod` (redundante). Quedan 20 variables predictoras.
2. **Preparación:** partición 80/20 estratificada; One-Hot y escalado dentro de un `Pipeline` ajustado solo con Train.
3. **Modelo 1:** Regresión Logística con `GridSearchCV` (5 folds), `C = 1` y `class_weight="balanced"`.
4. **Modelo 2:** Random Forest con `RandomizedSearchCV` y `StratifiedGroupKFold` (3 folds): 100 árboles,
   profundidad 20, hojas de 2 registros.
5. **Evaluación:** comparación sobre Test con matriz de confusión, exactitud, F1, recall y ROC/AUC.

## Resultados principales
| Métrica (Test) | Regresión Logística | Random Forest |
|---|---|---|
| Exactitud | 0.51 | **0.59** |
| F1 macro | 0.49 | **0.57** |
| AUC (uno contra el resto) | 0.88 | **0.90** |
| Recall de homicidio | **0.78** | 0.49 |

**Modelo seleccionado: Random Forest.** Gana en F1 macro, la métrica principal, y en AUC. Las variables con más peso
son el tipo de víctima (vehículo o persona) y el lugar (distrito y su volumen de delitos). Como detecta menos
homicidios que la Regresión Logística, se recomienda revisión humana en los casos violentos.
