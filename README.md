# house_pricing_A — EDA + modelo baseline de precios de casas

[![CCDS Project template](https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter)](https://cookiecutter-data-science.drivendata.org/)

## Objetivo

Hacer un **análisis exploratorio (EDA)** y construir un **modelo baseline reproducible y bien
documentado** para predecir el precio de venta de casas (`SalePrice`).

Alcance del ejercicio:

- Solo EDA y modelos baseline: sin feature engineering avanzado ni modelos complejos.
- Los **entregables principales son los notebooks** de `notebooks/`.
- Solo se usa `data/raw/train.csv`. `test.csv` **no** se usa para evaluar y **no** se genera
  `submission.csv`.

## Dataset

Es el dataset de la competición de Kaggle *House Prices: Advanced Regression Techniques*: ventas de
viviendas en Ames, Iowa (EE. UU.), 2006–2010, recopiladas por Dean De Cock (2011, *Journal of
Statistics Education*).

| Archivo (`data/raw/`) | Contenido | Uso en este ejercicio |
| --- | --- | --- |
| `train.csv` | 1460 casas × 81 columnas (`Id`, 79 variables, `SalePrice`) | EDA, entrenamiento y validación |
| `data_description.txt` | Diccionario de las 79 variables y sus códigos | Interpretar variables y nulos |
| `test.csv` | 1459 casas sin `SalePrice` | **No se usa** |
| `sample_submission.csv` | Formato de envío a Kaggle | **No se usa** |

Características relevantes encontradas en el EDA:

- 36 variables numéricas (sin `Id` ni `SalePrice`) y 43 categóricas. No hay filas duplicadas.
- 19 columnas tienen nulos. En la mayoría, `NA` significa **"no tiene"** (piscina, garaje, sótano…), según
  `data_description.txt`. En `MasVnrType`, pandas convierte el texto `"None"` en NaN (864 de 872 nulos).
- `SalePrice` tiene asimetría positiva (asimetría = 1.88); con `log1p` baja a 0.12.

## Estructura del proyecto

```text
house_pricing_A/
├─ data/
│  ├─ raw/                     <- CSV originales (inmutables; no versionados)
│  ├─ processed/               <- (vacío: los notebooks no guardan datos transformados)
│  ├─ interim/  external/      <- carpetas de la plantilla (sin uso)
├─ notebooks/
│  ├─ 01_eda.ipynb             <- ENTREGABLE: análisis exploratorio
│  ├─ 02_baseline_model.ipynb  <- ENTREGABLE: modelos baseline
│  └─ 1.0-*, 1.1-*             <- notebooks previos (no modificados)
├─ models/
│  └─ baseline_model.joblib    <- mejor modelo (pipeline completo; no versionado)
├─ reports/
│  ├─ figures/                 <- 01_eda-*.png, 02_baseline-*.png (y 1.0-*.png previos)
│  └─ metrics/
│     ├─ eda_summary.json
│     └─ baseline_metrics.json
├─ requirements.txt            <- dependencias con versiones fijadas
├─ README.md
├─ .gitignore
└─ (plantilla, sin uso en este ejercicio: house_pricing/, docs/, references/,
    Makefile, pyproject.toml, environment.yml, pipeline_config.yaml, LICENSE)
```

## Instalación

Requisitos: [Anaconda/Miniconda](https://docs.conda.io/) (recomendado) o Python 3.11 con `pip`, y
los archivos del dataset en `data/raw/`.

### Opción A: conda (recomendada; es el entorno usado en este proyecto)

```bash
# Si el entorno ya existe:
conda activate house_pricing_A

# Si no existe:
conda create -n house_pricing_A python=3.11 -y
conda activate house_pricing_A
pip install -r requirements.txt
```

> **Importante (Windows + conda):** activa siempre el entorno con `conda activate house_pricing_A`, y no
> llames directamente a `...\envs\house_pricing_A\python.exe`. Sin activar, el `PATH` no incluye
> `envs\house_pricing_A\Library\bin` y numpy puede cargar una librería BLAS de otra instalación. En
> este equipo eso provocó un cierre nativo (`0xc06d007f`) al predecir con Ridge. El kernel
> `house_pricing_a` ya configura ese `PATH`, así que los notebooks no se ven afectados.

### Opción B: venv + pip

```bash
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# Linux / macOS:         source .venv/bin/activate
pip install -r requirements.txt
```

> `requirements.txt` fija las versiones exactas con las que se verificó el proyecto (Python 3.11.18,
> pandas 3.1.1, numpy 2.4.6, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2, joblib 1.6.0).
> `environment.yml` viene de la plantilla original y no fija versiones.

### Registrar el kernel de Jupyter (una sola vez)

Los notebooks usan el kernel `house_pricing_a`. Regístralo con el entorno activado:

```bash
python -m ipykernel install --user --name house_pricing_a --display-name "Python (house_pricing_A)"
```

**VS Code:** selecciona el intérprete del entorno (`Ctrl+Shift+P` → *Python: Select Interpreter* →
`house_pricing_A`) y, en los notebooks, el kernel **Python (house_pricing_A)**.

## Cómo ejecutar los notebooks

Ejecuta los comandos desde la raíz del proyecto (`house_pricing_A/`), con el entorno activado, y
**en orden**:

| Orden | Notebook | Genera |
| --- | --- | --- |
| 1 | `notebooks/01_eda.ipynb` | `reports/figures/01_eda-*.png` (6), `reports/metrics/eda_summary.json` |
| 2 | `notebooks/02_baseline_model.ipynb` | `reports/figures/02_baseline-*.png` (4), `reports/metrics/baseline_metrics.json`, `models/baseline_model.joblib` |

**De punta a punta, sin interfaz:**

```bash
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=house_pricing_a notebooks/01_eda.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=house_pricing_a notebooks/02_baseline_model.ipynb
```

**Interactivo:**

```bash
python -m jupyterlab
```

> Se usa `python -m ...` en lugar de `jupyter nbconvert` o `jupyter lab`. `jupyter <subcomando>` busca
> el ejecutable en el `PATH` y, con varias instalaciones de Anaconda, puede resolver a la de *base* en
> vez de a la del entorno. Se verificó que eso ocurre en este equipo.

Las rutas y parámetros (como `RANDOM_STATE = 42`) se definen en la primera celda de cada notebook.
La raíz del proyecto se detecta automáticamente, así que los notebooks funcionan igual si se lanzan
desde la raíz o desde `notebooks/`. En este equipo, `02_baseline_model.ipynb` tarda menos de un minuto.

## Modelos baseline

Todos los modelos se entrenan con el mismo protocolo:

1. **Split** train/validation 80/20 con `random_state=42`: 1168 casas de entrenamiento y 292 de validación.
2. **Atípicos:** se eliminan de la partición de entrenamiento las casas con `GrLivArea > 4000` y
   `SalePrice < 300000` (Id 524 y 1299, ventas atípicas identificadas en el EDA). Se hace **después del
   split**, y la validación queda intacta. Ninguno cayó en validación. Train final: 1166 casas.
3. **Preprocesamiento** con un `Pipeline` / `ColumnTransformer` de scikit-learn **dentro de cada modelo**:
   - Numéricas (35): `SimpleImputer(median)`, más `StandardScaler` solo para Ridge.
   - Categóricas (44, incluida `MSSubClass` convertida a texto): `SimpleImputer(constant="None")` +
     `OneHotEncoder(handle_unknown="ignore")`, con 314 columnas resultantes.
4. **Objetivo:** se entrena sobre `log1p(SalePrice)` con `TransformedTargetRegressor`. Las predicciones y las
   métricas se expresan en USD.
5. **Selección:** se elige el menor RMSE medio en **validación cruzada de 5 folds sobre la partición de
   entrenamiento**. La partición de validación queda como evaluación *hold-out* independiente.

| Modelo | Configuración |
| --- | --- |
| `DummyRegressor` | Predice la mediana de train. Es la referencia mínima. |
| **Ridge** | `RidgeCV` con 30 valores de alpha entre 10⁻² y 10³, elegido por CV interna en train (alpha ≈ 18.87). |
| Random Forest | `n_estimators=300`, `max_features=0.33`, `random_state=42`. Sin ajuste de hiperparámetros. |

**Control de data leakage:** `test.csv` no se usa. Toda transformación que aprende parámetros (medianas,
categorías del one-hot, media y desviación del escalado, alpha de Ridge) se ajusta solo con los datos de
entrenamiento de cada `fit`, tanto en el split como en cada fold. El EDA no transforma ni guarda datos.

## Métricas obtenidas

Validación hold-out (292 casas). Valores en USD, salvo el RMSE log1p. Fuente:
`reports/metrics/baseline_metrics.json`.

| Modelo | RMSE | MAE | R² | RMSE log1p | CV RMSE en train (5-fold, media ± std) |
| --- | --- | --- | --- | --- | --- |
| **Ridge** ✅ mejor | **22,136** | **14,764** | **0.936** | **0.130** | 19,581 ± 1,268 |
| Random Forest | 28,316 | 16,575 | 0.895 | 0.146 | 26,941 ± 1,757 |
| Dummy (mediana) | 88,667 | 59,568 | −0.025 | 0.432 | 79,047 ± 1,567 |

- **Ridge** es el mejor modelo y está guardado en `models/baseline_model.joblib`. El archivo contiene el
  pipeline completo (preprocesamiento, modelo y transformación del objetivo), entrenado con la partición
  de entrenamiento. Reduce el RMSE del Dummy en un 75 %.
- **Random Forest** sobreajusta (R² de 0.982 en train frente a 0.895 en validación) y subestima las casas caras.
- Los mayores errores de Ridge se concentran en ventas `Partial` (casas nuevas) y en la cola de precios altos.

Uso del modelo guardado:

```python
import joblib, pandas as pd
model = joblib.load("models/baseline_model.joblib")
X = pd.read_csv("data/raw/train.csv").drop(columns=["Id", "SalePrice"])
X["MSSubClass"] = X["MSSubClass"].astype(str)   # misma conversión que en el entrenamiento
precios = model.predict(X)                       # USD
```

## Decisiones

- Se conserva la estructura de la plantilla cookiecutter-data-science. Los notebooks previos (`1.0-*`,
  `1.1-*`), sus figuras y el paquete `house_pricing/` no se modifican. Los notebooks nuevos no dependen
  de ese paquete.
- `-e .` se quitó de `requirements.txt` porque los notebooks no importan el paquete `house_pricing`.
- No se crean scripts auxiliares: toda la lógica vive en los notebooks.
- Datos (`data/`) y modelos serializados (`models/`) se excluyen del control de versiones
  (ver `.gitignore`). Las métricas JSON y las figuras sí se versionan.
- Los nulos categóricos se imputan con la constante `"None"`, que conserva el significado
  "no tiene la característica". En los pocos casos de dato realmente perdido (`Electrical`: 1, `MasVnrType`: 8)
  también acaban en esa categoría, una simplificación aceptable para un baseline.

## Limitaciones

- **Una sola partición de validación** de 292 casas: las métricas tienen varianza. El CV en train muestra
  ±1.3k de desviación en el RMSE de Ridge.
- **Sin feature engineering:** no se crean variables como área total, edad de la casa o
  calidades ordinales codificadas como números, ni interacciones.
- **Sin ajuste de hiperparámetros** del Random Forest, y no se prueban modelos de boosting.
- **Eliminación de atípicos con una regla fija** inspirada en la documentación del dataset. Mejora el
  ajuste en train, pero la regla no se aplica a datos nuevos.
- El modelo guardado se entrenó con el 80 % de `train.csv`. No se reentrenó con todos los datos.
- La cola de precios altos y las ventas `Partial` concentran los mayores errores.
- Ámbito geográfico y temporal limitado (Ames, 2006–2010): el modelo no es generalizable a otros mercados.

## Próximos pasos

1. **Feature engineering básico:** área total (`TotalBsmtSF + 1stFlrSF + 2ndFlrSF`), edad al vender
   (`YrSold − YearBuilt`), años desde la remodelación, total de baños, y codificación ordinal de calidades
   (`Ex > Gd > TA > Fa > Po`).
2. **Transformar variables asimétricas** (por ejemplo `log1p` de áreas) para el modelo lineal y probar Lasso
   o ElasticNet para seleccionar variables.
3. **Gradient boosting** (`HistGradientBoostingRegressor`) con ajuste de hiperparámetros por CV sobre train.
4. **Evaluación más robusta:** CV repetida o anidada en lugar de un único hold-out.
5. **Reentrenar el modelo final** con todo `train.csv` una vez fijada la configuración y, si se amplía el
   alcance, generar predicciones sobre `test.csv`.
6. Analizar los errores en ventas `Partial` y en casas de lujo (variables de interacción y
   `SaleCondition` × `Neighborhood`).
