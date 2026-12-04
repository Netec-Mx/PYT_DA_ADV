# Práctica: Realizar análisis exploratorio, calcular estadísticas y correlaciones e interpretar distribuciones y anomalías

## Metadatos

| Campo | Valor |
|---|---|
| Duración | 120 minutos |
| Complejidad | Media |
| Nivel de Bloom | Aplicar |

### Descripción general

El participante generará un conjunto reproducible de campañas comerciales con variables numéricas y categóricas, datos ausentes, duplicados y extremos deliberados. Realizará una exploración estadística, comparará distribuciones, investigará anomalías y relaciones lineales, y conservará evidencias gráficas y conclusiones sin eliminar automáticamente observaciones extremas.

### Objetivos de aprendizaje

- Calcular e interpretar medidas de tendencia central, dispersión y cuartiles.
- Comparar distribuciones normal y uniforme, aplicar la regla empírica y calcular un intervalo t del 95 % para la media.
- Examinar correlaciones de Pearson y reconocer posibles relaciones redundantes entre predictores.
- Detectar candidatos atípicos mediante IQR, puntuación z y MAD.
- Interpretar histogramas, KDE, boxplots, gráficos de barras, dispersión, regplot, pairplot y mapas de calor.
- Documentar hallazgos, limitaciones y decisiones sobre la calidad de los datos.

### Prerrequisitos

- Haber revisado la sección 3.1 y los fundamentos de Python de los capítulos anteriores.
- Disponer de permisos de escritura y acceso a Internet para instalar dependencias.
- No se requieren archivos de prácticas anteriores.

### Conocimientos requeridos

- Variables, funciones, listas, diccionarios, importaciones y ejecución de scripts.
- Lectura de CSV y nociones de DataFrame, selección de columnas y valores ausentes.
- Conceptos de promedio, porcentaje y lectura de ejes cartesianos. Las fórmulas estadísticas se explican durante la actividad.
- Uso de VS Code, PowerShell y entornos virtuales.

### Software requerido

| Componente | Versión |
|---|---|
| Windows | 10 u 11 |
| Python | 3.12.1 |
| VS Code | Versión estable y extensión Python de Microsoft |
| PowerShell | Externo para preparar carpeta; integrado para el resto |
| pandas | 2.2.3 |
| numpy | 2.3.5 |
| scipy | 1.17.0 |
| matplotlib | 3.10.8 |
| seaborn | 0.13.2 |

### Resultado esperado

Se obtendrá un CSV original reproducible de 121 filas, un conjunto de trabajo de 120 registros únicos, tablas de estadísticas y correlaciones, un listado de candidatos atípicos, siete imágenes PNG y un informe Markdown de interpretación. Se distinguirán observaciones extremas de errores confirmados, correlación de causalidad y dispersión de incertidumbre de la media.

## Instrucciones de la práctica

### Paso 1: Crear el proyecto y abrir VS Code (5 min)

**Objetivo:** Preparar un espacio independiente.

**Instrucciones:**

En PowerShell externo, desde la ubicación donde guardas tus prácticas, ejecuta:

```powershell
New-Item -ItemType Directory -Path practica_3_1
Set-Location practica_3_1
code .
```

A partir de aquí trabaja exclusivamente en VS Code. Abre Terminal > Nueva terminal y comprueba que es PowerShell y que estás en la carpeta del proyecto con `Get-Location`.

**Resultado esperado:** VS Code abierto en practica_3_1.

### Paso 2: Configurar el entorno virtual (12 min)

**Objetivo:** Aislar las dependencias.

**Instrucciones:**

En la terminal integrada ejecuta:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys; print(sys.executable)"
```

Comprueba Python 3.12.1 y selecciona el intérprete `.venv\Scripts\python.exe` mediante Ctrl+Shift+P > Python: Select Interpreter. Desde el explorador crea `requirements.txt` con:

```text
pandas==2.2.3
numpy==2.3.5
scipy==1.17.0
matplotlib==3.10.8
seaborn==0.13.2
```

Guarda e instala:

```powershell
python -m pip install -r requirements.txt
python -m pip check
python -c "import pandas, numpy, scipy, matplotlib, seaborn; print('Importaciones correctas')"
```

**Resultado esperado:** Entorno activo, importaciones correctas y sin dependencias incompatibles.

### Paso 3: Generar los datos sintéticos (13 min)

**Objetivo:** Conservar una fuente reproducible con problemas deliberados.

**Instrucciones:**

En el explorador de VS Code crea las carpetas `datos`, `scripts` y `salidas`. Crea `scripts/generar_datos.py`:

```python
from pathlib import Path
import numpy as np
import pandas as pd

RAIZ = Path(__file__).resolve().parent.parent
rng = np.random.default_rng(42)
n = 120
inversion = rng.integers(1000, 5001, n)
visitas = (1.2 * inversion + rng.normal(0, 250, n)).round().astype(int)
ventas = (5000 + 5 * inversion + rng.normal(0, 1800, n)).round(2)
datos = pd.DataFrame({
    "campana_id": range(1, n + 1),
    "canal": rng.choice(["Web", "Tienda", "App"], n),
    "inversion": inversion,
    "visitas": visitas,
    "descuento_pct": rng.choice([5, 10, 15, 20], n),
    "ventas": ventas,
    "dias_entrega": rng.choice([2, 3, 4, 5, 6], n,
                              p=[.2, .35, .25, .15, .05])
})
datos.loc[[4, 19], "ventas"] = np.nan
datos.loc[8, "canal"] = None
datos.loc[[12, 20], "dias_entrega"] = [18, 25]
datos.loc[30, "ventas"] = 85000
datos = pd.concat([datos, datos.iloc[[0]]], ignore_index=True)
datos.to_csv(RAIZ / "datos" / "campanas.csv", index=False)
print("Filas generadas:", len(datos))
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/generar_datos.py
```

**Resultado esperado:** 121 filas. La semilla 42 permite repetir la generación; los extremos se introducen deliberadamente, no se consideran errores confirmados.

### Paso 4: Inspeccionar la calidad de los datos (10 min)

**Objetivo:** Distinguir duplicados, ausencias y extremos antes de calcular.

**Instrucciones:**

Crea `scripts/explorar.py`. Conserva el original y elimina únicamente el duplicado exacto en una copia de trabajo. No imputes ausencias ni elimines extremos.

```python
from pathlib import Path
import pandas as pd

RAIZ = Path(__file__).resolve().parent.parent
datos = pd.read_csv(RAIZ / "datos" / "campanas.csv")
print("Dimensiones:", datos.shape)
print(datos.head())
print(datos.dtypes)
print("Ausentes:", datos.isna().sum())
print("Duplicados exactos:", datos.duplicated().sum())
trabajo = datos.drop_duplicates()
assert trabajo["campana_id"].is_unique
trabajo.to_csv(RAIZ / "datos" / "campanas_trabajo.csv", index=False)
print("Filas de trabajo:", len(trabajo))
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/explorar.py
```

**Resultado esperado:** 121 filas y 7 columnas; 2 ventas ausentes, 1 canal ausente, 1 duplicado exacto y 120 filas de trabajo. Los análisis numéricos omitirán solo ausencias de las variables utilizadas.

### Paso 5: Calcular estadísticas descriptivas (12 min)

**Objetivo:** Comparar valor típico y dispersión.

**Instrucciones:**

Crea `scripts/descriptivos.py`. La varianza muestral promedia desviaciones cuadráticas con divisor n−1; la desviación estándar es su raíz y conserva las unidades originales. IQR = Q3 − Q1; rango = máximo − mínimo.

```python
from pathlib import Path
import pandas as pd

RAIZ = Path(__file__).resolve().parent.parent
datos = pd.read_csv(RAIZ / "datos" / "campanas_trabajo.csv")
columnas = ["inversion", "visitas", "descuento_pct", "ventas", "dias_entrega"]
x = datos[columnas]
resumen = x.describe().T
resumen["varianza"] = x.var(ddof=1)
resumen["rango"] = x.max() - x.min()
resumen["iqr"] = x.quantile(.75) - x.quantile(.25)
print(resumen.round(2).to_string())
print("Moda de días:", datos["dias_entrega"].mode().tolist())
print("Moda de canal:", datos["canal"].mode().tolist())
print("Mediana de ventas:", datos["ventas"].median())
resumen.to_csv(RAIZ / "salidas" / "estadisticas.csv")
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/descriptivos.py
```

**Resultado esperado:** Tabla con cinco variables; ventas tiene 118 observaciones. Compara media y mediana de ventas y días de entrega. La moda puede contener más de un valor.

### Paso 6: Comparar distribuciones y calcular el intervalo de confianza (15 min)

**Objetivo:** Diferenciar dispersión individual e incertidumbre de la media.

**Instrucciones:**

Crea `scripts/distribuciones.py`. Usa muestras simuladas independientes para ilustrar normalidad y el IC t, sin asumir que las ventas comerciales son normales. El error estándar es s/√n; el margen es ese error multiplicado por el valor crítico t.

```python
from pathlib import Path
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
import seaborn as sns

RAIZ = Path(__file__).resolve().parent.parent
rng = np.random.default_rng(42)
normal = rng.normal(50, 10, 1000)
uniforme = rng.uniform(20, 80, 1000)
media = normal.mean()
s = normal.std(ddof=1)
for k in (1, 2, 3):
    porcentaje = 100 * np.mean(np.abs(normal - media) <= k * s)
    print(f"Dentro de {k} desviaciones: {porcentaje:.1f}%")
n = len(normal)
error = stats.sem(normal)
margen = stats.t.ppf(.975, df=n-1) * error
print(f"Media: {media:.2f}; IC 95%: [{media-margen:.2f}, {media+margen:.2f}]")
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
sns.histplot(normal, kde=True, color="steelblue", ax=axes[0])
axes[0].set_title("Normal")
sns.histplot(uniforme, kde=True, color="steelblue", ax=axes[1])
axes[1].set_title("Uniforme")
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "01_distribuciones.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/distribuciones.py
```

**Resultado esperado:** Porcentajes próximos a 68, 95 y 99.7; IC cercano a 50. Abre la imagen y cierra la ventana gráfica para continuar. El IC no contiene necesariamente el 95 % de los datos: en repeticiones, aproximadamente el 95 % de los intervalos construidos así cubriría la media poblacional.

### Paso 7: Investigar candidatos atípicos (15 min)

**Objetivo:** Comparar IQR, z y MAD sin borrar registros.

**Instrucciones:**

Crea `scripts/atipicos.py`. IQR marca valores fuera de Q1−1.5×IQR y Q3+1.5×IQR; 3×IQR identifica extremos. z expresa distancia a la media en desviaciones estándar; su umbral 3 es orientativo bajo normalidad. MAD es la mediana de las distancias absolutas a la mediana; z modificado = 0.67449×(x−mediana)/MAD, con umbral orientativo 3.5.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

RAIZ = Path(__file__).resolve().parent.parent
datos = pd.read_csv(RAIZ / "datos" / "campanas_trabajo.csv")
x = datos["dias_entrega"]
q1, q3 = x.quantile([.25, .75])
iqr = q3 - q1
li, ls = q1 - 1.5*iqr, q3 + 1.5*iqr
mediana = x.median()
mad = (x-mediana).abs().median()
s = x.std(ddof=1)
assert mad > 0 and s > 0, "Dispersión nula: revisar método"
datos["atipico_iqr"] = (x < li) | (x > ls)
datos["extremo_iqr"] = (x < q1-3*iqr) | (x > q3+3*iqr)
datos["z"] = (x-x.mean())/s
datos["z_modificado"] = .67449*(x-mediana)/mad
datos["atipico_z"] = datos["z"].abs() > 3
datos["atipico_mad"] = datos["z_modificado"].abs() > 3.5
marcas = ["atipico_iqr", "extremo_iqr", "atipico_z", "atipico_mad"]
candidatos = datos.loc[datos[marcas].any(axis=1)]
print("Límites IQR:", li, ls, "MAD:", mad)
print(candidatos[["campana_id", "dias_entrega"] + marcas].to_string(index=False))
candidatos.to_csv(RAIZ / "salidas" / "candidatos_atipicos.csv", index=False)
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
sns.histplot(x, discrete=True, kde=True, color="steelblue", ax=axes[0])
sns.boxplot(y=x, color="lightblue", ax=axes[1])
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "02_entregas.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/atipicos.py
```

**Resultado esperado:** Campañas 13 y 21 (18 y 25 días) aparecen como candidatas. El histograma muestra asimetría; z se usa aquí como comparación, no como criterio definitivo. Investiga posibles causas antes de eliminar.

### Paso 8: Examinar correlaciones y relaciones lineales (15 min)

**Objetivo:** Interpretar Pearson y sensibilidad a extremos.

**Instrucciones:**

Crea `scripts/correlaciones.py`. Pearson varía entre −1 y 1; cerca de cero no descarta relaciones no lineales. Compara el resultado con y sin la campaña 31 solo como análisis de sensibilidad; no modifiques el CSV de trabajo.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

RAIZ = Path(__file__).resolve().parent.parent
datos = pd.read_csv(RAIZ / "datos" / "campanas_trabajo.csv")
cols = ["inversion", "visitas", "descuento_pct", "ventas"]
x = datos[cols].dropna()
matriz = x.corr(method="pearson")
print("Observaciones completas:", len(x))
print(matriz.round(3))
print("Sin campaña 31:", datos.loc[datos.campana_id != 31, cols].dropna().corr().loc["inversion", "ventas"])
matriz.to_csv(RAIZ / "salidas" / "correlaciones.csv")
fig, ax = plt.subplots(figsize=(7, 5))
sns.heatmap(matriz, annot=True, fmt=".2f", vmin=-1, vmax=1,
            center=0, cmap="coolwarm", ax=ax)
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "03_correlaciones.png", dpi=140)
plt.show()
plt.close(fig)
fig, ax = plt.subplots(figsize=(7, 5))
sns.regplot(color="steelblue", data=x, x="inversion", y="ventas", ci=None, ax=ax)
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "04_tendencia.png", dpi=140)
plt.show()
plt.close(fig)
g = sns.pairplot(x, diag_kind="hist", plot_kws={"color": "steelblue"}, diag_kws={"color": "steelblue"})
g.savefig(RAIZ / "salidas" / "05_pairplot.png", dpi=120)
plt.show()
plt.close(g.figure)
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/correlaciones.py
```

**Resultado esperado:** 118 observaciones completas; inversión y visitas fuertemente correlacionadas. Identifica el punto extremo de ventas y compara los coeficientes. La línea es exploratoria, no un modelo predictivo validado. Correlación alta entre predictores sugiere posible multicolinealidad, no causalidad. Para relaciones monótonas no lineales u ordinales, considerar Spearman o Kendall; no se calculan aquí.

### Paso 9: Comparar categorías y visualizar múltiples variables (10 min)

**Objetivo:** Interpretar patrones por canal, color y tamaño.

**Instrucciones:**

Crea `scripts/visualizar.py`. La barra representa la mediana de ventas por canal, no el total. Las filas sin canal o ventas se excluyen solo de estos gráficos.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

RAIZ = Path(__file__).resolve().parent.parent
datos = pd.read_csv(RAIZ / "datos" / "campanas_trabajo.csv")
x = datos.dropna(subset=["canal", "ventas"])
medianas = x.groupby("canal")["ventas"].median().sort_values()
print(medianas.round(2))
fig, ax = plt.subplots(figsize=(7, 4))
medianas.plot.bar(ax=ax)
ax.set_ylabel("Mediana de ventas")
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "06_canales.png", dpi=140)
plt.show()
plt.close(fig)
fig, ax = plt.subplots(figsize=(8, 5))
sns.scatterplot(data=x, x="inversion", y="ventas", hue="canal",
                size="descuento_pct", sizes=(30, 150), ax=ax)
fig.tight_layout()
fig.savefig(RAIZ / "salidas" / "07_multivariado.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta en la terminal integrada:

```powershell
python scripts/visualizar.py
```

**Resultado esperado:** Tres barras y un gráfico de dispersión con color por canal y tamaño por descuento. No interpretes el tamaño como ventas ni atribuyas diferencias al canal sin controlar otros factores.

### Paso 10: Documentar y verificar los resultados (13 min)

**Objetivo:** Comunicar hallazgos con evidencia y limitaciones.

**Instrucciones:**

Crea `salidas/informe.md` desde el explorador y completa con tus resultados reales:

```markdown
# Informe exploratorio de campañas
## Calidad de datos
- Filas originales y únicas:
- Ausencias por columna:
## Estadísticas descriptivas
- Media y mediana de ventas e interpretación:
- Desviación estándar e IQR de días de entrega:
## Distribuciones e incertidumbre
- Diferencia entre normal y uniforme:
- Porcentajes observados e IC del 95 %:
## Anomalías
- Identificadores y métodos que los marcaron:
- Hipótesis sobre su origen y acción de verificación:
## Relaciones
- Pearson inversión-visitas e inversión-ventas:
- Efecto de excluir temporalmente la campaña 31:
- Interpretación por canal y descuento:
## Limitaciones y conclusión
- Qué puede y qué no puede concluirse:
```

Comprueba los archivos desde la terminal integrada:

```powershell
Get-ChildItem datos
Get-ChildItem salidas
```

Abre las siete imágenes en VS Code. Conserva el original, la copia de trabajo y los scripts. Al terminar ejecuta `deactivate`.

**Resultado esperado:** Dos CSV en datos, tres CSV y siete PNG en salidas, además del informe Markdown completado. Las conclusiones citan cifras y gráficos, reconocen que los datos son sintéticos y no afirman causalidad.

## Preguntas de repaso

1. ¿Por qué la mediana puede representar mejor las ventas cuando existe un extremo?
2. ¿Qué diferencia existe entre desviación estándar e intervalo de confianza de la media?
3. ¿Cuándo es apropiada la regla empírica 68-95-99.7?
4. ¿Por qué IQR, z y MAD pueden marcar observaciones diferentes?
5. ¿Qué indica una correlación alta entre inversión y visitas? ¿Demuestra causalidad?
6. ¿Por qué se conserva la campaña 31 en el conjunto de trabajo?

## Referencias

- Presentación PYT_DA_ADV, sección 3.1, diapositivas 136–161.
- https://pandas.pydata.org/docs/
- https://numpy.org/doc/
- https://docs.scipy.org/doc/scipy/reference/stats.html
- https://matplotlib.org/stable/
- https://seaborn.pydata.org/

## Solución de problemas

| Problema | Solución |
|---|---|
| PowerShell impide activar `.venv` | Si la política institucional lo permite, ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` y vuelve a activar. No cambies políticas globales. |
| Intérprete incorrecto | Ejecuta `python -c "import sys; print(sys.executable)"` y selecciona el intérprete de `.venv` en VS Code. |
| `ModuleNotFoundError` | Con el entorno activo ejecuta `python -m pip install -r requirements.txt` y `python -m pip check`. |
| No se instala una versión fijada | Comprueba `python --version`, conexión, arquitectura y acceso al índice de paquetes. Consulta al instructor antes de cambiar versiones. |
| `FileNotFoundError` | Verifica `Get-Location`, las carpetas y que ejecutaste generar_datos.py y explorar.py en ese orden. |
| `KeyError` | Revisa los nombres de columnas y que el CSV no fue editado manualmente. |
| El script parece detenido | `plt.show()` espera a que cierres la ventana gráfica. Los PNG se guardan antes de mostrarla. |
| No aparece una ventana gráfica | Abre el PNG desde salidas. Si el backend gráfico falla, agrega `import matplotlib; matplotlib.use("Agg")` antes de importar pyplot y omite `plt.show()`; conserva `savefig`. |
| MAD o desviación igual a cero | No dividas entre cero; revisa si la variable es constante y utiliza un método alternativo apropiado. |
| Resultados diferentes | Comprueba semilla, versiones y que no cambiaste datos; vuelve a generar y explorar antes de ejecutar los demás scripts. |
| Archivo CSV bloqueado | Cierra Excel u otro programa que lo esté utilizando y vuelve a ejecutar. |

No elimines valores extremos ni sustituyas ausencias solo para obtener los resultados esperados.


---

# Práctica: Estimar distribuciones con bootstrapping, ajustar regresiones lineal y logística e interpretar coeficientes

## Metadatos

| Campo | Valor |
|---|---|
| Duración | 120 minutos |
| Complejidad | Difícil |
| Nivel de Bloom | Aplicar |

### Descripción general

Una empresa desea estimar el gasto mensual de sus clientes, comprender los factores asociados al importe de compra y estudiar el abandono del servicio. Se simulará una población conocida para comparar métodos de muestreo y estimar incertidumbre. Después se ajustarán dos regresiones y se evaluarán sobre datos no utilizados en el ajuste. Los datos son sintéticos y no representan clientes reales.

### Objetivos de aprendizaje

- Distinguir población, muestra, error de muestreo y sesgo; comparar métodos de selección.
- Estimar distribuciones muestrales de la media y mediana mediante bootstrap con NumPy.
- Calcular e interpretar intervalos de confianza clásicos y bootstrap.
- Diferenciar variables discretas, continuas y binarias y elegir la regresión adecuada.
- Ajustar regresión lineal múltiple con Statsmodels, interpretar coeficientes y diagnosticar residuos.
- Ajustar regresión logística con Scikit-learn e interpretar probabilidades, log-odds y odds ratios.
- Evaluar modelos sobre datos no vistos, comparar subgrupos y documentar supuestos, sesgos y limitaciones.

### Prerrequisitos

- Haber revisado las secciones 3.1 y 3.2; se recomienda haber realizado la práctica 3.1.
- Permisos de escritura y acceso a Internet para instalar paquetes.
- No se necesitan archivos de prácticas anteriores.

### Conocimientos requeridos

- Python: funciones, estructuras de datos, importaciones y ejecución de scripts.
- Lectura de CSV, selección de columnas de DataFrame y operaciones numéricas básicas.
- Media, mediana, desviación estándar, correlación y lectura de gráficos.
- Uso básico de VS Code, PowerShell y entornos virtuales. Las fórmulas nuevas se explican durante la práctica.

### Software requerido

| Componente | Versión |
|---|---|
| Windows | 10 u 11 |
| Python | 3.12.1 |
| VS Code | Versión estable y extensión Python de Microsoft |
| PowerShell | Externo para preparar carpeta; integrado para el resto |
| pandas | 2.2.3 |
| numpy | 2.3.5 |
| scipy | 1.17.0 |
| matplotlib | 3.10.8 |
| seaborn | 0.13.2 |
| statsmodels | 0.14.6 |
| scikit-learn | 1.8.0 |

### Resultado esperado

El participante generará una población sintética de 1,000 clientes y comparará cuatro muestras de 100 registros. Obtendrá distribuciones bootstrap de la media y mediana, intervalos de confianza y una comparación del efecto del sesgo de selección. Ajustará modelos lineal y logístico, interpretará sus coeficientes y evaluará errores y discriminación sobre datos de prueba. Entregará tablas CSV, gráficos PNG, resúmenes de modelos y un informe Markdown con conclusiones y limitaciones. No se pretende demostrar causalidad ni desplegar modelos.

## Instrucciones de la práctica

### Paso 1: Crear el proyecto y abrir VS Code (5 min)

**Objetivo:** Preparar un proyecto independiente.

En PowerShell externo, desde la ubicación de las prácticas:

```powershell
New-Item -ItemType Directory -Path practica_3_2
Set-Location practica_3_2
code .
```

A partir de aquí realiza todo en VS Code. Abre Terminal > Nueva terminal y verifica con `Get-Location` que estás en la carpeta del proyecto y que la terminal es PowerShell.

**Resultado esperado:** VS Code abierto en `practica_3_2`.

### Paso 2: Configurar el entorno (12 min)

**Objetivo:** Aislar y verificar dependencias.

En la terminal integrada:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys; print(sys.executable)"
```

Verifica Python 3.12.1. Selecciona `.venv\Scripts\python.exe` mediante Ctrl+Shift+P > Python: Select Interpreter. Crea `requirements.txt` desde el explorador de VS Code:

```text
pandas==2.2.3
numpy==2.3.5
scipy==1.17.0
matplotlib==3.10.8
seaborn==0.13.2
statsmodels==0.14.6
scikit-learn==1.8.0
```

```powershell
python -m pip install -r requirements.txt
python -m pip check
python -c "import numpy, pandas, scipy, matplotlib, seaborn, statsmodels, sklearn; print('Importaciones correctas')"
```

Crea las carpetas `datos`, `scripts` y `salidas` desde el explorador de VS Code.

**Resultado esperado:** Entorno activo, importaciones correctas y sin conflictos reportados por pip.

### Paso 3: Generar la población sintética (10 min)

**Objetivo:** Disponer de datos reproducibles con objetivos continuo y binario.

**Instrucciones:**

La semilla fija reproduce los datos. `gasto_mensual` e `importe_compra` son continuas; visitas, meses, uso y reclamos son discretas; abandono es binaria (1 = abandono). Canal es categórica. La probabilidad simulada no se guarda como predictor para evitar fuga de información.

Desde el explorador de VS Code crea `scripts/generar.py` y guarda el siguiente código:

```python
import numpy as np
import pandas as pd
from pathlib import Path

raiz = Path(__file__).resolve().parent.parent
rng = np.random.default_rng(42)
n = 1000
canal = rng.choice(["Web", "Tienda"], n, p=[0.6, 0.4])
visitas = rng.poisson(6, n) + 1
meses = rng.integers(1, 37, n)
campana = rng.uniform(10, 80, n).round(2)
uso = rng.poisson(5, n) + 1
reclamos = rng.poisson(1.5, n)
gasto = rng.lognormal(4.5, 0.45, n) + 35 * (canal == "Web")
importe = 80 + 12 * visitas + 2 * meses + 1.5 * campana + rng.normal(0, 20, n)
logit = 0.8 - 0.35 * uso + 0.65 * reclamos - 0.035 * meses
prob = 1 / (1 + np.exp(-logit))
clientes = pd.DataFrame({
    "cliente_id": np.arange(1, n + 1), "canal": canal,
    "gasto_mensual": gasto.round(2), "visitas_web": visitas,
    "meses_cliente": meses, "gasto_campana": campana,
    "importe_compra": importe.round(2), "uso_semanal": uso,
    "reclamos": reclamos, "abandono": rng.binomial(1, prob)
})
clientes.to_csv(raiz / "datos/clientes.csv", index=False)
print(clientes.shape)
print(clientes["abandono"].value_counts())
print(clientes.groupby("canal")["gasto_mensual"].mean())
```

En la terminal integrada ejecuta:

```powershell
python scripts/generar.py
```

**Resultado esperado:** 1,000 filas y 10 columnas; ambas clases de abandono presentes.

### Paso 4: Comparar métodos de muestreo (13 min)

**Objetivo:** Distinguir variación aleatoria y sesgo de selección.

**Instrucciones:**

La población completa solo se conoce por tratarse de una simulación. El error observado es media muestral menos media poblacional. El muestreo sistemático toma cada décimo registro desde un inicio aleatorio; un orden periódico podría sesgarlo. El estratificado conserva aproximadamente las proporciones de canal. Identifica además ejemplos de sesgo de no respuesta, supervivencia, medición y temporal (no simulados).

Desde el explorador de VS Code crea `scripts/muestreo.py` y guarda el siguiente código:

```python
from pathlib import Path
import numpy as np
import pandas as pd

raiz = Path(__file__).resolve().parent.parent
p = pd.read_csv(raiz / "datos/clientes.csv")
rng = np.random.default_rng(42)
aleatoria = p.sample(n=100, random_state=42)
sistematica = p.iloc[rng.integers(0, 10)::10]
# Asignación proporcional redondeada; el último grupo completa 100.
grupos = list(p.groupby("canal"))
n1 = round(len(grupos[0][1]) / len(p) * 100)
estratificada = pd.concat([g.sample(n=k, random_state=42+i)
    for i, ((_, g), k) in enumerate(zip(grupos, [n1, 100-n1]))])
conveniencia = p[p["canal"] == "Web"].head(100)
media_real = p["gasto_mensual"].mean()
filas = []
for nombre, m in [("aleatoria", aleatoria), ("sistematica", sistematica),
                  ("estratificada", estratificada), ("conveniencia", conveniencia)]:
    media = m["gasto_mensual"].mean()
    filas.append({"metodo": nombre, "n": len(m), "media": media,
                  "error": media-media_real, "pct_web": 100*m["canal"].eq("Web").mean()})
print("Media poblacional:", round(media_real, 2))
tabla = pd.DataFrame(filas)
print(tabla.round(2).to_string(index=False))
tabla.to_csv(raiz / "salidas/muestreo.csv", index=False)
aleatoria.to_csv(raiz / "datos/muestra.csv", index=False)
conveniencia.to_csv(raiz / "datos/muestra_web.csv", index=False)
```

En la terminal integrada ejecuta:

```powershell
python scripts/muestreo.py
```

**Resultado esperado:** Cuatro muestras de 100 filas; conveniencia tiene 100 % Web. Se generan los dos CSV de muestras y la tabla comparativa.

### Paso 5: Bootstrap de media y mediana e intervalos (20 min)

**Objetivo:** Cuantificar incertidumbre y comprobar que remuestrear no elimina sesgos.

**Instrucciones:**

Cada remuestra tiene 100 observaciones seleccionadas con reemplazo; una observación puede repetirse. El error estándar bootstrap es la desviación de las 10,000 estimaciones. Para la media, el error estándar clásico es s/√n y el IC es media ± t crítico × error estándar. El IC bootstrap usa los percentiles 2.5 y 97.5. Un IC frecuentista del 95 % significa que el procedimiento cubriría el parámetro en aproximadamente 95 % de repeticiones bajo sus supuestos, no que el parámetro fijo tenga 95 % de probabilidad de estar en este intervalo. Compara media con media, no media con mediana. La fórmula t supone independencia y una distribución muestral aproximadamente normal; la corrección por población finita se omite como aproximación didáctica. Bootstrap simple no corrige sesgos ni es adecuado para series dependientes sin adaptación.

Desde el explorador de VS Code crea `scripts/bootstrap.py` y guarda el siguiente código:

```python
from pathlib import Path
import numpy as np
import pandas as pd
from scipy import stats
import matplotlib.pyplot as plt
import seaborn as sns

raiz = Path(__file__).resolve().parent.parent
rng = np.random.default_rng(42)
filas = []
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
for nombre, archivo in [("aleatoria", "muestra.csv"), ("web", "muestra_web.csv")]:
    x = pd.read_csv(raiz / "datos" / archivo)["gasto_mensual"].to_numpy()
    n = len(x)
    remuestras = rng.choice(x, size=(10000, n), replace=True)
    medias = remuestras.mean(axis=1)
    medianas = np.median(remuestras, axis=1)
    for estadistico, valor, dist in [("media", x.mean(), medias),
                                     ("mediana", np.median(x), medianas)]:
        inferior, superior = np.percentile(dist, [2.5, 97.5])
        filas.append([nombre, estadistico, "bootstrap", valor,
                      dist.std(ddof=1), inferior, superior])
    for nivel in [0.95, 0.99]:
        ee = stats.sem(x)
        margen = stats.t.ppf((1+nivel)/2, df=n-1)*ee
        filas.append([nombre, "media", f"t_{nivel}", x.mean(), ee,
                      x.mean()-margen, x.mean()+margen])
    sns.histplot(medias, bins=30, ax=ejes[0], label=nombre, alpha=0.4, color="steelblue" if nombre=="aleatoria" else "orange")
    sns.histplot(medianas, bins=30, ax=ejes[1], label=nombre, alpha=0.4, color="steelblue" if nombre=="aleatoria" else "orange")
for ax, titulo in zip(ejes, ["Medias bootstrap", "Medianas bootstrap"]):
    ax.set_title(titulo)
    ax.legend()
fig.tight_layout()
fig.savefig(raiz / "salidas/bootstrap.png", dpi=150)
plt.close(fig)
tabla = pd.DataFrame(filas, columns=["muestra", "estadistico", "metodo", "estimacion", "error_estandar", "inferior", "superior"])
print(tabla.round(2).to_string(index=False))
tabla.to_csv(raiz / "salidas/intervalos.csv", index=False)
```

En la terminal integrada ejecuta:

```powershell
python scripts/bootstrap.py
```

**Resultado esperado:** Ocho filas de estimaciones e intervalos y `bootstrap.png`. El IC clásico del 99 % es más ancho que el del 95 % para la misma muestra.

### Paso 6: Ajustar regresión lineal múltiple (20 min)

**Objetivo:** Interpretar coeficientes y evaluar predicciones fuera del entrenamiento.

**Instrucciones:**

El modelo estima Y = intercepto + suma de coeficiente × predictor. Un coeficiente de 12 significa aproximadamente 12 unidades monetarias adicionales por visita, manteniendo los demás predictores constantes. R² compara el error cuadrático con el de predecir la media; puede ser negativo en prueba. RMSE penaliza más los errores grandes y MAE promedia errores absolutos. Ambos se expresan en unidades monetarias. VIF cercano a 1 indica poca redundancia; valores elevados ameritan investigación. En residuos, una curva sugiere falta de linealidad y un embudo, varianza no constante. La independencia depende del diseño de datos. Los diagnósticos no prueban causalidad.

Desde el explorador de VS Code crea `scripts/lineal.py` y guarda el siguiente código:

```python
from pathlib import Path
import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.stats.outliers_influence import variance_inflation_factor
from sklearn.model_selection import train_test_split
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error
import matplotlib.pyplot as plt

raiz = Path(__file__).resolve().parent.parent
p = pd.read_csv(raiz / "datos/clientes.csv")
X = p[["visitas_web", "meses_cliente", "gasto_campana"]]
y = p["importe_compra"]
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.30, random_state=42)
X_tr = sm.add_constant(X_tr, has_constant="add")
X_te = sm.add_constant(X_te, has_constant="add")
modelo = sm.OLS(y_tr, X_tr).fit()
pred = modelo.predict(X_te)
print(modelo.summary())
metricas = {"R2": r2_score(y_te, pred), "RMSE": np.sqrt(mean_squared_error(y_te, pred)),
            "MAE": mean_absolute_error(y_te, pred)}
print("Prueba:", metricas)
vif = pd.Series([variance_inflation_factor(X_tr.to_numpy(), i)
                 for i in range(1, X_tr.shape[1])], index=X_tr.columns[1:])
print("VIF:\n", vif)
fig, ax = plt.subplots()
ax.scatter(modelo.fittedvalues, modelo.resid, alpha=0.4)
ax.axhline(0, color="red", linestyle="--")
ax.set(xlabel="Valores ajustados", ylabel="Residuos", title="Diagnóstico de entrenamiento")
fig.tight_layout()
fig.savefig(raiz / "salidas/residuos.png", dpi=150)
plt.close(fig)
(raiz / "salidas/modelo_lineal.txt").write_text(modelo.summary().as_text(), encoding="utf-8")
pd.DataFrame([metricas]).to_csv(raiz / "salidas/metricas_lineal.csv", index=False)
```

En la terminal integrada ejecuta:

```powershell
python scripts/lineal.py
```

**Resultado esperado:** 700 registros de entrenamiento y 300 de prueba; coeficientes cercanos a 12, 2 y 1.5, respectivamente. Se generan resumen, métricas y gráfico de residuos.

### Paso 7: Ajustar regresión logística (20 min)

**Objetivo:** Interpretar probabilidades y odds ratios y evaluar clasificación.

**Instrucciones:**

La logística estima log(p/(1-p)) = intercepto + suma de coeficientes × predictores. Las odds son p/(1-p); si p=0.2, odds=0.25. Un odds ratio de 2 duplica las odds, no necesariamente la probabilidad. El umbral predeterminado es 0.5. F1 combina precisión y recall mediante media armónica; ROC-AUC mide capacidad de ordenar positivos por encima de negativos, no calibración. El modelo usa regularización predeterminada; sus coeficientes son estimaciones penalizadas. La logística no exige normalidad ni homoscedasticidad de residuos; requiere revisar independencia, linealidad en logit, tamaño de clase minoritaria y separación completa. En esta simulación el logit se generó linealmente, pero eso no garantiza que los datos reales cumplan el supuesto.

Desde el explorador de VS Code crea `scripts/logistica.py` y guarda el siguiente código:

```python
from pathlib import Path
import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix, classification_report, f1_score, roc_auc_score, RocCurveDisplay
import matplotlib.pyplot as plt

raiz = Path(__file__).resolve().parent.parent
p = pd.read_csv(raiz / "datos/clientes.csv")
X = p[["uso_semanal", "reclamos", "meses_cliente"]]
y = p["abandono"]
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.30, random_state=42, stratify=y)
modelo = LogisticRegression(max_iter=1000)
modelo.fit(X_tr, y_tr)
prob = modelo.predict_proba(X_te)[:, 1]
pred = modelo.predict(X_te)
coef = pd.DataFrame({"variable": X.columns, "coeficiente": modelo.coef_[0],
                     "odds_ratio": np.exp(modelo.coef_[0])})
print(coef.round(3).to_string(index=False))
print("Clases entrenamiento:", y_tr.value_counts().to_dict())
print(confusion_matrix(y_te, pred, labels=[0, 1]))
print(classification_report(y_te, pred, zero_division=0))
print("ROC-AUC:", roc_auc_score(y_te, prob))
coef.to_csv(raiz / "salidas/odds_ratios.csv", index=False)
resultados = pd.DataFrame({"real": y_te, "probabilidad": prob, "prediccion": pred,
                           "canal": p.loc[y_te.index, "canal"]})
resultados.to_csv(raiz / "salidas/predicciones.csv", index=False)
fig, ax = plt.subplots()
RocCurveDisplay.from_predictions(y_te, prob, ax=ax)
ax.plot([0, 1], [0, 1], "--", color="gray")
fig.tight_layout()
fig.savefig(raiz / "salidas/roc.png", dpi=150)
plt.close(fig)
```

En la terminal integrada ejecuta:

```powershell
python scripts/logistica.py
```

**Resultado esperado:** 300 predicciones de prueba, matriz 2×2, reporte de clasificación, odds ratios y curva ROC. Se espera odds ratio mayor que 1 para reclamos y menor que 1 para uso y antigüedad.

### Paso 8: Evaluar subgrupos y limitaciones (10 min)

**Objetivo:** Reconocer diferencias de desempeño y revisar riesgos antes de usar el modelo.

**Instrucciones:**

Compara métricas considerando tamaño y prevalencia de abandono. Una diferencia no demuestra inequidad por sí sola. Revisa que no se use el abandono futuro ni la probabilidad simulada como predictor. Discute variables omitidas, sesgo histórico, sobreajuste, cambios de distribución y monitoreo futuro. Una separación perfecta o clases muy pequeñas pueden producir estimaciones inestables; no se afirma que la ausencia de advertencias descarte estos problemas.

Desde el explorador de VS Code crea `scripts/subgrupos.py` y guarda el siguiente código:

```python
from pathlib import Path
import pandas as pd
from sklearn.metrics import f1_score, roc_auc_score

raiz = Path(__file__).resolve().parent.parent
p = pd.read_csv(raiz / "salidas/predicciones.csv")
filas = []
for canal, g in p.groupby("canal"):
    auc = roc_auc_score(g.real, g.probabilidad) if g.real.nunique() == 2 else float("nan")
    filas.append({"canal": canal, "n": len(g), "positivos": int(g.real.sum()),
                  "F1": f1_score(g.real, g.prediccion, zero_division=0), "AUC": auc})
tabla = pd.DataFrame(filas)
print(tabla.round(3).to_string(index=False))
tabla.to_csv(raiz / "salidas/subgrupos.csv", index=False)
```

En la terminal integrada ejecuta:

```powershell
python scripts/subgrupos.py
```

**Resultado esperado:** Dos filas, Web y Tienda, con tamaños y métricas; la suma de tamaños es 300.

### Paso 9: Documentar resultados y finalizar (10 min)

**Objetivo:** Comunicar estimaciones, desempeño y limitaciones.

Crea `salidas/informe.md` desde VS Code y completa esta plantilla con tus resultados reales:

```markdown
# Informe de estadística inferencial y regresión
## Muestreo
Población objetivo, tamaño, método, media poblacional simulada y error de cada muestra:
Sesgos y limitaciones:
## Bootstrap e intervalos
Media y mediana estimadas, error estándar e IC 95 % (método y muestra):
Comparación IC 95 % y 99 % y efecto de selección Web:
## Regresión lineal
Coeficientes e interpretación, R², RMSE y MAE de prueba:
Diagnóstico de residuos y VIF:
## Regresión logística
Odds ratios, matriz de confusión, F1 y ROC-AUC:
Comparación por canal y limitaciones:
## Conclusiones
Qué podemos concluir, qué no podemos concluir y qué monitorearíamos:
```

Verifica desde la terminal integrada:

```powershell
Get-ChildItem datos
Get-ChildItem salidas
python -m pip check
```

**Resultado esperado:** Tres CSV de datos, seis scripts, seis CSV de resultados, tres PNG, un resumen TXT y un informe Markdown. Conserva los archivos y ejecuta `deactivate` cuando termines.

## Preguntas de repaso

1. ¿Qué diferencia hay entre error de muestreo y sesgo?
2. ¿Por qué se usa reemplazo en bootstrap? ¿Puede corregir una muestra sesgada?
3. ¿Qué significa un IC del 95 %? ¿Por qué el del 99 % es más ancho?
4. ¿Cuándo usar regresión lineal y cuándo logística?
5. ¿Qué indica un coeficiente lineal manteniendo los demás predictores constantes?
6. ¿Qué diferencia hay entre odds y probabilidad?
7. ¿Qué indican un patrón de embudo en residuos y un VIF elevado?
8. ¿Por qué no basta una ROC-AUC alta para decidir un umbral o afirmar buena calibración?
9. ¿Por qué separar entrenamiento y prueba y revisar subgrupos?

## Referencias

- Presentación PYT_DA_ADV, sección 3.2, diapositivas 162–186 y práctica de las diapositivas 188–189.
- NumPy: https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.choice.html
- SciPy: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.t.html
- Statsmodels: https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.OLS.html
- Scikit-learn: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
- Scikit-learn métricas: https://scikit-learn.org/stable/modules/model_evaluation.html

## Solución de problemas

| Problema | Solución |
|---|---|
| PowerShell bloquea Activate.ps1 | Si la política de la organización lo permite, ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` y vuelve a activar. Alternativamente usa `.\.venv\Scripts\python.exe` en lugar de `python`. |
| Python incorrecto o ModuleNotFoundError | Comprueba `python --version` y `python -c "import sys; print(sys.executable)"`; selecciona el intérprete correcto e instala con `python -m pip install -r requirements.txt`. |
| Conflicto de dependencias | Ejecuta `python -m pip check`; comprueba versión y arquitectura de Python. No cambies versiones al azar. |
| FileNotFoundError | Comprueba `Get-Location`, carpetas y nombres; ejecuta los scripts en orden, empezando por generar.py. |
| Error al guardar CSV | Cierra el archivo si está abierto en Excel y verifica permisos de escritura. |
| No aparece ventana gráfica | Es intencional: los gráficos se guardan como PNG. Ábrelos desde el explorador de VS Code. |
| ConvergenceWarning | Verifica datos y columnas; no ignores la advertencia. Revisa separación y escalas antes de interpretar coeficientes. |
| ROC-AUC indefinida | Verifica que existan ambas clases; en subgrupos el script deja NaN si solo hay una. |
| Resultados diferentes | Comprueba semillas, versiones, archivos y que no hayas modificado datos o particiones. Pequeñas diferencias numéricas son posibles. |