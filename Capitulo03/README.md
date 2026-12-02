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

## Descripción General

En este laboratorio se reutiliza el conjunto sintético explorado en el laboratorio 03-00-01 para estimar, mediante bootstrapping, la distribución muestral de una media y un intervalo de confianza empírico. También se ajustan modelos de regresión lineal y logística con variables justificadas por la exploración previa, se interpretan coeficientes en sus unidades y se comparan resultados al incluir o excluir un caso extremo. Los resultados preparados se guardan para su reutilización en el pipeline de preparación de datos del módulo 4.

## Objetivos de Aprendizaje

- [ ] Aplicar bootstrapping con NumPy para estimar la distribución muestral de la media de una variable numérica.
- [ ] Construir e interpretar un intervalo de confianza empírico basado en percentiles.
- [ ] Ajustar una regresión lineal simple, interpretar intercepto, pendiente, predicciones y residuos.
- [ ] Crear una variable binaria documentada y ajustar una regresión logística para interpretar probabilidades y razones de momios.
- [ ] Comparar el efecto de un caso extremo sobre estadísticas, intervalos y coeficientes sin establecer relaciones causales.

## Prerrequisitos

**Conocimientos necesarios**

- Análisis exploratorio realizado en el laboratorio 03-00-01.
- Media, mediana, dispersión, histogramas, boxplots, correlación de Pearson y detección de valores atípicos.
- Muestreo con reemplazo, percentiles e interpretación básica de intervalos de confianza.
- Uso básico de `NumPy`, `pandas`, `Matplotlib`, `Seaborn` y cuadernos Jupyter.
- Fundamentos de regresión lineal y logística: variable predictora, variable objetivo, coeficiente, probabilidad y residuo.

**Acceso necesario**

- Directorio raíz del proyecto del curso.
- Entorno virtual `.venv` creado previamente por el estudiante.
- Salidas o conjunto tabular sintético persistido durante el laboratorio 03-00-01.
- JupyterLab o Visual Studio Code configurado con el intérprete de `.venv`.
- Permiso de escritura en las carpetas `notebooks`, `salidas` y `evidencia`.

No se utilizan datos reales, PII, tokens, credenciales, servicios externos, contenedores ni puertos HTTP en este laboratorio.

## Entorno de Laboratorio

| Componente | Versión exacta | Arquitectura o edición | Fuente oficial |
|---|---:|---|---|
| Python | 3.12.11 | 64 bits | https://www.python.org/downloads/release/python-31211/ |
| NumPy | 2.2.6 | Paquete Python multiplataforma | https://numpy.org/doc/2.2/ |
| pandas | 3.0.0 | Paquete Python multiplataforma | https://pandas.pydata.org/docs/ |
| scikit-learn | 1.7.0 | Paquete Python multiplataforma | https://scikit-learn.org/1.7/ |
| Matplotlib | 3.10.3 | Paquete Python multiplataforma | https://matplotlib.org/stable/ |
| Seaborn | 0.13.2 | Paquete Python multiplataforma | https://seaborn.pydata.org/ |
| JupyterLab | 4.3.4 | Paquete Python multiplataforma | https://jupyterlab.readthedocs.io/en/stable/ |
| Visual Studio Code | 1.96.2 | Edición de 64 bits | https://code.visualstudio.com/updates/v1_96 |
| pip | 24.3.1 | Paquete Python multiplataforma | https://pip.pypa.io/en/stable/news/ |

El laboratorio no requiere Microsoft 365 Copilot, Copilot Chat, Microsoft Designer, Microsoft Planner ni otra herramienta de IA. Por tanto, no se requiere licencia, configuración ni autenticación para esos productos.

> **Nota de reproducibilidad:** use el estado aleatorio global `RANDOM_STATE_CURSO = 3102`. Un `prompt` es una instrucción temporal enviada a un sistema conversacional; no equivale a un mensaje de sistema ni a una configuración persistente de un asistente. Este laboratorio no depende de asistentes de IA para calcular, interpretar ni validar resultados.

Desde la raíz del proyecto, active el entorno virtual existente.

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS o Linux:**

```bash
source .venv/bin/activate
```

Instale o alinee únicamente las dependencias requeridas dentro de `.venv`:

```bash
python -m pip install --upgrade pip==24.3.1
python -m pip install numpy==2.2.6 pandas==3.0.0 scikit-learn==1.7.0 matplotlib==3.10.3 seaborn==0.13.2 jupyterlab==4.3.4
```

Compruebe versiones:

```bash
python -c "import sys, numpy, pandas, sklearn, matplotlib, seaborn; print('Python:', sys.version); print('NumPy:', numpy.__version__); print('pandas:', pandas.__version__); print('scikit-learn:', sklearn.__version__); print('Matplotlib:', matplotlib.__version__); print('Seaborn:', seaborn.__version__)"
```

## Instrucciones Paso a Paso

### Paso 1: Crear la estructura del laboratorio

**Objetivo:** Crear únicamente las carpetas y el cuaderno necesarios para el laboratorio actual, sin modificar los artefactos de 03-00-01.

**Instrucciones:**

1. Sitúese en la raíz del proyecto del curso.
2. Conserve sin cambios la base SQLite, las carpetas y las salidas de laboratorios anteriores.
3. Cree las carpetas de salida y evidencia para este laboratorio.
4. Cree el cuaderno `notebooks/lab_03_00_02_bootstrap_regresiones.ipynb`.

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path notebooks, salidas/lab_03_00_02, evidencia/lab_03_00_02
New-Item -ItemType File -Force -Path notebooks/lab_03_00_02_bootstrap_regresiones.ipynb
```

**macOS o Linux:**

```bash
mkdir -p notebooks salidas/lab_03_00_02 evidencia/lab_03_00_02
touch notebooks/lab_03_00_02_bootstrap_regresiones.ipynb
```

**Salida esperada:** Existen las carpetas `salidas/lab_03_00_02` y `evidencia/lab_03_00_02`, junto con el cuaderno indicado.

**Verificación:**

```bash
python -c "from pathlib import Path; print(Path('notebooks/lab_03_00_02_bootstrap_regresiones.ipynb').exists()); print(Path('salidas/lab_03_00_02').exists())"
```

### Paso 2: Abrir el cuaderno y documentar el contexto

**Objetivo:** Establecer un cuaderno reproducible con trazabilidad de datos, decisiones y resultados.

**Instrucciones:**

1. Abra `notebooks/lab_03_00_02_bootstrap_regresiones.ipynb` en JupyterLab o Visual Studio Code.
2. Seleccione el kernel asociado a `.venv`.
3. Agregue una primera celda Markdown con su nombre, fecha, identificador del laboratorio y la frase exacta: `Datos sintéticos; no contiene PII real.`
4. Agregue una segunda celda Markdown titulada `Pregunta analítica`.
5. Escriba la pregunta: **“¿Cuál es la media estimada de ventas del conjunto explorado y cómo se asocia la inversión publicitaria con las ventas y con la probabilidad estimada de ventas altas?”**

**Salida esperada:** El cuaderno contiene contexto, pregunta analítica y usa el entorno virtual correcto.

**Verificación:** Ejecute esta celda de código:

```python
import sys
print(sys.executable)
```

La ruta mostrada debe incluir `.venv`.

### Paso 3: Importar bibliotecas y definir rutas reproducibles

**Objetivo:** Configurar las bibliotecas, el estado aleatorio y las rutas de salida.

**Instrucciones:**

1. Inserte una celda de código después de las celdas Markdown.
2. Ejecute el código completo.
3. No cambie el valor de `RANDOM_STATE_CURSO`.
4. Observe las rutas generadas.

```python
from pathlib import Path
import json
import platform

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.metrics import r2_score, mean_absolute_error, accuracy_score

RANDOM_STATE_CURSO = 3102

RAIZ_PROYECTO = Path.cwd()
RUTA_SALIDA = RAIZ_PROYECTO / "salidas" / "lab_03_00_02"
RUTA_EVIDENCIA = RAIZ_PROYECTO / "evidencia" / "lab_03_00_02"

RUTA_SALIDA.mkdir(parents=True, exist_ok=True)
RUTA_EVIDENCIA.mkdir(parents=True, exist_ok=True)

sns.set_theme(style="whitegrid", context="notebook")

print(f"Estado aleatorio global: {RANDOM_STATE_CURSO}")
print(f"Proyecto: {RAIZ_PROYECTO.resolve()}")
print(f"Salida: {RUTA_SALIDA.resolve()}")
print(f"Python: {platform.python_version()}")
```

**Salida esperada:** Se muestra el valor `3102`, la raíz del proyecto y las rutas de salida.

**Verificación:** Reinicie el kernel, ejecute de nuevo la celda y confirme que `RANDOM_STATE_CURSO` sigue siendo `3102`.

### Paso 4: Localizar y cargar el conjunto reutilizado de 03-00-01

**Objetivo:** Reutilizar el conjunto tabular sintético persistido en el laboratorio anterior, sin regenerarlo ni reemplazarlo.

**Instrucciones:**

1. Ejecute la celda de búsqueda para listar archivos CSV y Parquet disponibles fuera de `.venv`.
2. Identifique el archivo de datos exportado o preparado en 03-00-01.
3. Asigne su ruta relativa a `RUTA_DATOS_ORIGEN`.
4. Ejecute la celda de carga y revise columnas, dimensiones y valores ausentes.
5. Si no encuentra un archivo reutilizable, vuelva a 03-00-01 y exporte el DataFrame ya explorado; no genere un conjunto nuevo.

```python
archivos_tabulares = [
    ruta for ruta in RAIZ_PROYECTO.rglob("*")
    if ruta.suffix.lower() in {".csv", ".parquet"}
    and ".venv" not in ruta.parts
    and "lab_03_00_02" not in ruta.parts
]

for ruta in sorted(archivos_tabulares):
    print(ruta.relative_to(RAIZ_PROYECTO))
```

Defina aquí el archivo correcto identificado en la salida anterior. El nombre es intencionalmente explícito para que quede documentada la procedencia real del archivo reutilizado.

```python
## Sustituya únicamente esta ruta por el archivo persistido en 03-00-01.
## Ejemplo frecuente: Path("salidas/lab_03_00_01/datos_eda.csv")
RUTA_DATOS_ORIGEN = Path("salidas/lab_03_00_01/datos_eda.csv")

if not RUTA_DATOS_ORIGEN.exists():
    raise FileNotFoundError(
        f"No se encontró {RUTA_DATOS_ORIGEN}. "
        "Indique la ruta del archivo tabular generado en 03-00-01; no regenere datos."
    )

if RUTA_DATOS_ORIGEN.suffix.lower() == ".csv":
    datos_originales = pd.read_csv(RUTA_DATOS_ORIGEN)
elif RUTA_DATOS_ORIGEN.suffix.lower() == ".parquet":
    datos_originales = pd.read_parquet(RUTA_DATOS_ORIGEN)
else:
    raise ValueError("El archivo reutilizado debe ser CSV o Parquet.")

datos = datos_originales.copy()
datos["fila_origen"] = datos.index

print("Dimensiones:", datos.shape)
display(datos.head())
display(datos.info())
display(datos.isna().sum().sort_values(ascending=False).to_frame("n_ausentes"))
```

**Salida esperada:** Se carga el conjunto tabular explorado anteriormente, con variables como `inversion_publicitaria`, `ventas`, `horas_estudio`, `satisfaccion` y `visitas_web` cuando estén presentes en el artefacto de 03-00-01.

**Verificación:**

```python
columnas_requeridas = {"inversion_publicitaria", "ventas"}
faltantes = columnas_requeridas.difference(datos.columns)

print("Columnas faltantes:", faltantes)
assert not faltantes, "Revise que se haya seleccionado el conjunto correcto de 03-00-01."
assert len(datos) > 10, "El conjunto debe contener más de 10 observaciones."
```

### Paso 5: Preparar la muestra analítica y registrar calidad

**Objetivo:** Construir una muestra analítica explícita para bootstrapping y regresión, preservando trazabilidad respecto a los registros originales.

**Instrucciones:**

1. Trabaje con `ventas` como variable numérica para la pregunta descriptiva.
2. Elimine solo filas con ausencias en las variables necesarias para cada cálculo.
3. No elimine aún casos extremos.
4. Registre el tamaño original y el tamaño de la muestra analítica.
5. Compare media y mediana para identificar sensibilidad potencial a valores extremos.

```python
variable_bootstrap = "ventas"
predictora = "inversion_publicitaria"
objetivo_continuo = "ventas"

muestra_bootstrap = datos[[variable_bootstrap, "fila_origen"]].dropna().copy()

muestra_regresion = datos[[predictora, objetivo_continuo, "fila_origen"]].dropna().copy()

resumen_calidad = pd.DataFrame({
    "etapa": ["datos originales", "muestra bootstrap", "muestra regresión"],
    "filas": [len(datos), len(muestra_bootstrap), len(muestra_regresion)],
    "filas_excluidas": [
        0,
        len(datos) - len(muestra_bootstrap),
        len(datos) - len(muestra_regresion)
    ]
})

display(resumen_calidad)

resumen_ventas = muestra_bootstrap[variable_bootstrap].agg(
    n="count",
    media="mean",
    mediana="median",
    desviacion_estandar="std",
    minimo="min",
    maximo="max"
)

display(resumen_ventas.to_frame("valor"))
```

**Salida esperada:** Se muestran los tamaños de las muestras y un resumen de `ventas`.

**Verificación:** Registre en una celda Markdown si la media y la mediana son similares o si difieren de forma relevante. Si difieren, indique que la media puede ser sensible a asimetría o valores extremos.

### Paso 6: Generar la distribución de remuestreo mediante bootstrapping

**Objetivo:** Estimar la distribución muestral de la media de ventas utilizando muestras con reemplazo.

**Instrucciones:**

1. Use 10 000 remuestras del mismo tamaño que la muestra analítica.
2. Utilice un generador de NumPy inicializado con `RANDOM_STATE_CURSO`.
3. Calcule la media de `ventas` en cada remuestra.
4. Conserve el vector de medias para cálculos y gráficos posteriores.

```python
n_remuestras = 10_000

ventas_limpias = muestra_bootstrap[variable_bootstrap].to_numpy()
n_muestra = len(ventas_limpias)

rng_bootstrap = np.random.default_rng(RANDOM_STATE_CURSO)

muestras_bootstrap = rng_bootstrap.choice(
    ventas_limpias,
    size=(n_remuestras, n_muestra),
    replace=True
)

medias_bootstrap = muestras_bootstrap.mean(axis=1)

print(f"Tamaño de la muestra original: {n_muestra}")
print(f"Número de remuestras: {n_remuestras}")
print(f"Media observada: {ventas_limpias.mean():.2f}")
print(f"Media de las medias bootstrap: {medias_bootstrap.mean():.2f}")
print(f"Desviación estándar bootstrap: {medias_bootstrap.std(ddof=1):.2f}")
```

**Salida esperada:** Se generan 10 000 medias bootstrap y la media de esas medias es cercana a la media observada.

**Verificación:**

```python
assert len(medias_bootstrap) == 10_000
assert np.isfinite(medias_bootstrap).all()
assert np.isclose(medias_bootstrap.mean(), ventas_limpias.mean(), rtol=0.02)

print("Distribución bootstrap válida: 10 000 estadísticas finitas generadas.")
```

### Paso 7: Visualizar la distribución bootstrap y calcular el intervalo empírico

**Objetivo:** Representar la distribución de medias remuestreadas y calcular un intervalo de confianza empírico del 95 %.

**Instrucciones:**

1. Calcule los percentiles 2,5 y 97,5 de las medias bootstrap.
2. Genere un histograma con una línea para la media observada y líneas para los límites del intervalo.
3. Guarde la figura en la carpeta de salida.
4. Redacte una interpretación breve debajo de la celda.

```python
nivel_confianza = 0.95
limite_inferior, limite_superior = np.percentile(medias_bootstrap, [2.5, 97.5])
media_observada = ventas_limpias.mean()

resultado_bootstrap = {
    "variable": variable_bootstrap,
    "estadistica": "media",
    "n_muestra": int(n_muestra),
    "n_remuestras": int(n_remuestras),
    "nivel_confianza": nivel_confianza,
    "media_observada": float(media_observada),
    "limite_inferior_ic_percentil": float(limite_inferior),
    "limite_superior_ic_percentil": float(limite_superior),
}

print(resultado_bootstrap)
```

```python
fig, ax = plt.subplots(figsize=(10, 6))

sns.histplot(medias_bootstrap, bins=35, kde=True, color="#4C78A8", ax=ax)
ax.axvline(media_observada, color="black", linestyle="-", linewidth=2, label="Media observada")
ax.axvline(limite_inferior, color="#E45756", linestyle="--", linewidth=2, label="IC 95 % percentil")
ax.axvline(limite_superior, color="#E45756", linestyle="--", linewidth=2)

ax.set_title("Distribución bootstrap de la media de ventas")
ax.set_xlabel("Media de ventas por remuestra")
ax.set_ylabel("Frecuencia")
ax.legend()

ruta_figura_bootstrap = RUTA_SALIDA / "distribucion_bootstrap_media_ventas.png"
fig.savefig(ruta_figura_bootstrap, dpi=150, bbox_inches="tight")
plt.show()

print(f"Figura guardada en: {ruta_figura_bootstrap}")
```

**Salida esperada:** Un histograma de medias bootstrap con la media original y los límites del intervalo empírico.

**Verificación:** Agregue una celda Markdown que incluya los valores del intervalo y estas tres afirmaciones:

1. El intervalo representa la variabilidad de la **media estimada** bajo remuestreo de la muestra disponible.
2. El intervalo no demuestra causalidad ni garantiza que cada observación individual esté dentro de sus límites.
3. El bootstrapping no corrige sesgos de origen, errores de captura, duplicados ni falta de representatividad de los datos iniciales.

### Paso 8: Revisar el efecto descriptivo de un caso extremo

**Objetivo:** Identificar de manera reproducible un caso potencialmente extremo en la predictora y comparar medidas sensibles y robustas.

**Instrucciones:**

1. Calcule los límites IQR para `inversion_publicitaria`.
2. Marque los casos que estén fuera de esos límites.
3. Si hay varios, seleccione como caso de comparación el que tenga mayor distancia absoluta a la mediana.
4. Si no hay casos fuera del IQR, seleccione el registro más alejado de la mediana y documente que es un caso de sensibilidad, no necesariamente un valor atípico confirmado.
5. Compare media y mediana de ventas con y sin ese caso.

```python
q1 = muestra_regresion[predictora].quantile(0.25)
q3 = muestra_regresion[predictora].quantile(0.75)
iqr = q3 - q1
limite_iqr_inferior = q1 - 1.5 * iqr
limite_iqr_superior = q3 + 1.5 * iqr

muestra_regresion["es_extremo_iqr"] = (
    (muestra_regresion[predictora] < limite_iqr_inferior)
    | (muestra_regresion[predictora] > limite_iqr_superior)
)

candidatos_extremos = muestra_regresion.loc[
    muestra_regresion["es_extremo_iqr"]
].copy()

if candidatos_extremos.empty:
    candidatos_extremos = muestra_regresion.copy()
    criterio_extremo = "mayor distancia absoluta a la mediana; no hubo casos fuera de 1,5 × IQR"
else:
    criterio_extremo = "caso fuera de los límites de 1,5 × IQR"

mediana_predictora = muestra_regresion[predictora].median()
candidatos_extremos["distancia_mediana"] = (
    candidatos_extremos[predictora] - mediana_predictora
).abs()

caso_extremo = candidatos_extremos.loc[
    candidatos_extremos["distancia_mediana"].idxmax()
]

fila_extrema = int(caso_extremo["fila_origen"])

print("Criterio:", criterio_extremo)
print("Fila de origen seleccionada:", fila_extrema)
display(caso_extremo.to_frame("valor"))
```

```python
comparacion_extremo = pd.DataFrame({
    "escenario": ["incluye caso seleccionado", "excluye caso seleccionado"],
    "n": [
        len(muestra_regresion),
        len(muestra_regresion[muestra_regresion["fila_origen"] != fila_extrema])
    ],
    "media_ventas": [
        muestra_regresion[objetivo_continuo].mean(),
        muestra_regresion.loc[
            muestra_regresion["fila_origen"] != fila_extrema, objetivo_continuo
        ].mean()
    ],
    "mediana_ventas": [
        muestra_regresion[objetivo_continuo].median(),
        muestra_regresion.loc[
            muestra_regresion["fila_origen"] != fila_extrema, objetivo_continuo
        ].median()
    ]
})

display(comparacion_extremo)
```

**Salida esperada:** Se identifica una fila de origen para el análisis de sensibilidad y se muestra una comparación con y sin ese caso.

**Verificación:** En una celda Markdown, indique si el cambio afecta más a la media o a la mediana. No elimine definitivamente el registro: el análisis debe conservar ambos escenarios.

### Paso 9: Ajustar e interpretar la regresión lineal simple

**Objetivo:** Modelar la asociación lineal entre inversión publicitaria y ventas, e interpretar sus coeficientes en unidades comprensibles.

**Instrucciones:**

1. Use `inversion_publicitaria` como predictora y `ventas` como objetivo continuo.
2. Calcule la correlación de Pearson.
3. Ajuste una regresión lineal simple con todos los casos válidos.
4. Calcule pendiente, intercepto, predicciones, residuos, \(R^2\), MAE y una predicción para una inversión representativa.
5. No interprete el modelo como evidencia causal.

```python
X_lineal = muestra_regresion[[predictora]]
y_lineal = muestra_regresion[objetivo_continuo]

correlacion_pearson = X_lineal[predictora].corr(y_lineal, method="pearson")

modelo_lineal = LinearRegression()
modelo_lineal.fit(X_lineal, y_lineal)

muestra_regresion["prediccion_lineal"] = modelo_lineal.predict(X_lineal)
muestra_regresion["residuo_lineal"] = (
    y_lineal - muestra_regresion["prediccion_lineal"]
)

pendiente = float(modelo_lineal.coef_[0])
intercepto = float(modelo_lineal.intercept_)
r2_lineal = float(r2_score(y_lineal, muestra_regresion["prediccion_lineal"]))
mae_lineal = float(mean_absolute_error(y_lineal, muestra_regresion["prediccion_lineal"]))

inversion_representativa = float(X_lineal[predictora].median())
prediccion_representativa = float(
    modelo_lineal.predict(pd.DataFrame({predictora: [inversion_representativa]}))[0]
)

resultado_lineal = {
    "predictora": predictora,
    "objetivo": objetivo_continuo,
    "correlacion_pearson": correlacion_pearson,
    "intercepto": intercepto,
    "pendiente": pendiente,
    "r2": r2_lineal,
    "mae": mae_lineal,
    "inversion_representativa": inversion_representativa,
    "prediccion_en_inversion_representativa": prediccion_representativa,
}

pd.Series(resultado_lineal, name="regresion_lineal").to_frame()
```

**Salida esperada:** Se muestran la correlación, el intercepto, la pendiente, \(R^2\), MAE y una predicción.

**Verificación:** Agregue una interpretación en Markdown con esta estructura, sustituyendo valores:

- **Pendiente:** por cada unidad adicional de `inversion_publicitaria`, el modelo estima un cambio promedio de `pendiente` unidades en `ventas`, dentro del rango observado.
- **Intercepto:** representa las ventas estimadas cuando la inversión es cero; puede carecer de utilidad práctica si cero está fuera del rango observado.
- **Limitación:** la asociación observada no demuestra que la inversión cause las ventas; pueden existir variables de confusión, sesgos o mecanismos no medidos.

### Paso 10: Visualizar ajuste lineal y residuos

**Objetivo:** Revisar visualmente la relación, el ajuste lineal y discrepancias relevantes.

**Instrucciones:**

1. Genere un gráfico de dispersión con recta de regresión.
2. Destaque el caso extremo seleccionado.
3. Genere un gráfico de residuos frente a valores predichos.
4. Guarde ambas visualizaciones.

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

sns.scatterplot(
    data=muestra_regresion,
    x=predictora,
    y=objetivo_continuo,
    color="#4C78A8",
    ax=axes[0],
    label="Observaciones"
)

orden = muestra_regresion.sort_values(predictora)
axes[0].plot(
    orden[predictora],
    orden["prediccion_lineal"],
    color="#E45756",
    linewidth=2,
    label="Regresión lineal"
)

caso_resaltado = muestra_regresion[
    muestra_regresion["fila_origen"] == fila_extrema
]

axes[0].scatter(
    caso_resaltado[predictora],
    caso_resaltado[objetivo_continuo],
    color="black",
    s=100,
    marker="X",
    label="Caso de sensibilidad"
)

axes[0].set_title("Inversión publicitaria y ventas")
axes[0].set_xlabel("Inversión publicitaria")
axes[0].set_ylabel("Ventas")
axes[0].legend()

sns.scatterplot(
    data=muestra_regresion,
    x="prediccion_lineal",
    y="residuo_lineal",
    color="#59A14F",
    ax=axes[1]
)
axes[1].axhline(0, color="black", linestyle="--", linewidth=1)
axes[1].set_title("Residuos frente a valores predichos")
axes[1].set_xlabel("Ventas predichas")
axes[1].set_ylabel("Residuo observado - predicho")

plt.tight_layout()

ruta_figura_lineal = RUTA_SALIDA / "regresion_lineal_y_residuos.png"
fig.savefig(ruta_figura_lineal, dpi=150, bbox_inches="tight")
plt.show()
```

**Salida esperada:** Se muestran dos paneles: relación con recta estimada y residuos frente a predicciones.

**Verificación:** En una celda Markdown, describa al menos una observación visual:

- Si los residuos parecen dispersos alrededor de cero sin patrón claro, indique que el ajuste lineal es una aproximación razonable, no una garantía.
- Si observa curvatura, dispersión creciente o un punto dominante, indique que existen limitaciones para el supuesto de linealidad u homocedasticidad.
- Mencione explícitamente si el caso seleccionado parece influyente.

### Paso 11: Crear una variable objetivo binaria documentada

**Objetivo:** Construir una variable binaria a partir de una condición reproducible sobre datos existentes.

**Instrucciones:**

1. Defina `ventas_altas` como 1 cuando `ventas` sea mayor o igual que la mediana de ventas de la muestra de regresión.
2. Defina `ventas_altas` como 0 en caso contrario.
3. Documente que el umbral es una decisión analítica para este ejercicio, no una clasificación oficial de negocio.
4. Revise el balance de clases.

```python
umbral_ventas_altas = float(muestra_regresion[objetivo_continuo].median())

muestra_regresion["ventas_altas"] = (
    muestra_regresion[objetivo_continuo] >= umbral_ventas_altas
).astype(int)

conteo_clases = muestra_regresion["ventas_altas"].value_counts().sort_index()
proporcion_clases = muestra_regresion["ventas_altas"].value_counts(
    normalize=True
).sort_index()

resumen_objetivo_binario = pd.DataFrame({
    "conteo": conteo_clases,
    "proporcion": proporcion_clases
})
resumen_objetivo_binario.index = ["ventas_no_altas_0", "ventas_altas_1"]

print(f"Umbral documentado para ventas_altas: {umbral_ventas_altas:.2f}")
display(resumen_objetivo_binario)
```

**Salida esperada:** Se crea `ventas_altas` y se muestra su distribución.

**Verificación:**

```python
assert set(muestra_regresion["ventas_altas"].unique()) == {0, 1}
assert muestra_regresion["ventas_altas"].sum() > 0
assert (muestra_regresion["ventas_altas"] == 0).sum() > 0

print("Objetivo binario válido: ambas clases están presentes.")
```

### Paso 12: Ajustar e interpretar la regresión logística

**Objetivo:** Estimar la probabilidad de ventas altas a partir de la inversión publicitaria e interpretar el coeficiente con cautela.

**Instrucciones:**

1. Ajuste una regresión logística con `inversion_publicitaria` como predictora.
2. Use `random_state=RANDOM_STATE_CURSO`.
3. Calcule probabilidades estimadas para cada observación.
4. Calcule la razón de momios mediante `np.exp(coeficiente)`.
5. Prediga la probabilidad para una inversión baja, mediana y alta observadas.
6. No interprete la probabilidad como certeza ni como causalidad.

```python
X_logistica = muestra_regresion[[predictora]]
y_logistica = muestra_regresion["ventas_altas"]

modelo_logistico = LogisticRegression(
    random_state=RANDOM_STATE_CURSO,
    solver="lbfgs",
    max_iter=1000
)
modelo_logistico.fit(X_logistica, y_logistica)

muestra_regresion["probabilidad_ventas_altas"] = (
    modelo_logistico.predict_proba(X_logistica)[:, 1]
)
muestra_regresion["clase_predicha_05"] = modelo_logistico.predict(X_logistica)

coeficiente_logistico = float(modelo_logistico.coef_[0][0])
intercepto_logistico = float(modelo_logistico.intercept_[0])
razon_momios = float(np.exp(coeficiente_logistico))
exactitud_entrenamiento = float(
    accuracy_score(y_logistica, muestra_regresion["clase_predicha_05"])
)

niveles_inversion = pd.DataFrame({
    predictora: [
        float(X_logistica[predictora].min()),
        float(X_logistica[predictora].median()),
        float(X_logistica[predictora].max())
    ]
})

niveles_inversion["probabilidad_estimada_ventas_altas"] = (
    modelo_logistico.predict_proba(niveles_inversion[[predictora]])[:, 1]
)

resultado_logistico = {
    "objetivo_binario": "ventas_altas = 1 si ventas >= mediana de ventas",
    "umbral_ventas_altas": umbral_ventas_altas,
    "intercepto_logistico": intercepto_logistico,
    "coeficiente_inversion_publicitaria": coeficiente_logistico,
    "razon_momios_por_unidad": razon_momios,
    "exactitud_en_misma_muestra": exactitud_entrenamiento,
}

display(pd.Series(resultado_logistico, name="regresion_logistica").to_frame())
display(niveles_inversion)
```

**Salida esperada:** Se muestran coeficiente, intercepto, razón de momios, exactitud en la misma muestra y probabilidades estimadas.

**Verificación:** Redacte una interpretación que incluya estas precauciones:

- Una probabilidad estimada de 0,70 significa que el modelo asigna 70 % de probabilidad a `ventas_altas` bajo sus parámetros y datos observados; no significa certeza.
- La razón de momios corresponde a una unidad de la escala original de inversión. Si una unidad monetaria es demasiado pequeña para comunicar el efecto, interprete el coeficiente para 100 o 1 000 unidades, multiplicando el coeficiente antes de aplicar `exp`.
- La exactitud calculada sobre la misma muestra de ajuste es descriptiva y no prueba desempeño en datos nuevos.

### Paso 13: Visualizar probabilidades logísticas y comparar el caso extremo

**Objetivo:** Observar la curva logística estimada y comparar coeficientes con y sin el caso seleccionado.

**Instrucciones:**

1. Genere valores ordenados en el rango observado de inversión.
2. Calcule sus probabilidades estimadas.
3. Grafique observaciones binarias y curva logística.
4. Ajuste un segundo modelo excluyendo el caso de sensibilidad.
5. Compare coeficientes, razón de momios y probabilidades.

```python
rango_inversion = np.linspace(
    X_logistica[predictora].min(),
    X_logistica[predictora].max(),
    200
)

rejilla_inversion = pd.DataFrame({predictora: rango_inversion})
probabilidades_rejilla = modelo_logistico.predict_proba(rejilla_inversion)[:, 1]

fig, ax = plt.subplots(figsize=(10, 6))

sns.scatterplot(
    data=muestra_regresion,
    x=predictora,
    y="ventas_altas",
    hue="es_extremo_iqr",
    palette={False: "#4C78A8", True: "#E45756"},
    ax=ax
)

ax.plot(
    rango_inversion,
    probabilidades_rejilla,
    color="black",
    linewidth=2,
    label="Probabilidad logística estimada"
)

ax.set_title("Probabilidad estimada de ventas altas")
ax.set_xlabel("Inversión publicitaria")
ax.set_ylabel("Probabilidad de ventas_altas = 1")
ax.set_ylim(-0.05, 1.05)
ax.legend(title="Caso fuera de IQR")

ruta_figura_logistica = RUTA_SALIDA / "regresion_logistica_probabilidades.png"
fig.savefig(ruta_figura_logistica, dpi=150, bbox_inches="tight")
plt.show()
```

```python
muestra_sin_extremo = muestra_regresion[
    muestra_regresion["fila_origen"] != fila_extrema
].copy()

modelo_lineal_sin_extremo = LinearRegression()
modelo_lineal_sin_extremo.fit(
    muestra_sin_extremo[[predictora]],
    muestra_sin_extremo[objetivo_continuo]
)

modelo_logistico_sin_extremo = LogisticRegression(
    random_state=RANDOM_STATE_CURSO,
    solver="lbfgs",
    max_iter=1000
)
modelo_logistico_sin_extremo.fit(
    muestra_sin_extremo[[predictora]],
    muestra_sin_extremo["ventas_altas"]
)

comparacion_modelos = pd.DataFrame({
    "modelo": [
        "lineal_con_caso",
        "lineal_sin_caso",
        "logistico_con_caso",
        "logistico_sin_caso"
    ],
    "coeficiente_predictora": [
        float(modelo_lineal.coef_[0]),
        float(modelo_lineal_sin_extremo.coef_[0]),
        float(modelo_logistico.coef_[0][0]),
        float(modelo_logistico_sin_extremo.coef_[0][0])
    ],
    "intercepto": [
        float(modelo_lineal.intercept_),
        float(modelo_lineal_sin_extremo.intercept_),
        float(modelo_logistico.intercept_[0]),
        float(modelo_logistico_sin_extremo.intercept_[0])
    ],
    "razon_momios_si_aplica": [
        np.nan,
        np.nan,
        float(np.exp(modelo_logistico.coef_[0][0])),
        float(np.exp(modelo_logistico_sin_extremo.coef_[0][0]))
    ]
})

display(comparacion_modelos)
```

**Salida esperada:** Se visualiza una curva logística y una tabla comparativa de modelos con y sin el caso seleccionado.

**Verificación:** En una celda Markdown, responda:

1. ¿La pendiente lineal cambia al excluir el caso?
2. ¿La razón de momios logística cambia de manera relevante?
3. ¿El caso parece influyente para la estimación?
4. ¿La exclusión se justifica como corrección de un error comprobado o solo como análisis de sensibilidad?

La eliminación definitiva solo sería apropiada si existe evidencia documentada de error de captura, duplicado indebido o incumplimiento de la definición de la población analítica.

### Paso 14: Guardar datos preparados, métricas y trazabilidad

**Objetivo:** Persistir artefactos reutilizables para el módulo 4, sin sobrescribir el conjunto original.

**Instrucciones:**

1. Exporte los datos preparados con la variable binaria, predicciones, residuos y marca de caso extremo.
2. Exporte la comparación de modelos.
3. Cree un archivo JSON con decisiones, tamaños muestrales, intervalo bootstrap y resultados principales.
4. Mantenga el archivo original sin modificar.

```python
columnas_preparadas = [
    "fila_origen",
    predictora,
    objetivo_continuo,
    "es_extremo_iqr",
    "prediccion_lineal",
    "residuo_lineal",
    "ventas_altas",
    "probabilidad_ventas_altas",
    "clase_predicha_05"
]

datos_preparados = muestra_regresion[columnas_preparadas].copy()

ruta_datos_preparados = RUTA_SALIDA / "datos_preparados_bootstrap_regresiones.parquet"
ruta_comparacion = RUTA_SALIDA / "comparacion_modelos_extremo.csv"
ruta_metricas = RUTA_SALIDA / "metricas_y_trazabilidad.json"

datos_preparados.to_parquet(ruta_datos_preparados, index=False)
comparacion_modelos.to_csv(ruta_comparacion, index=False)

trazabilidad = {
    "laboratorio": "03-00-02",
    "datos_sinteticos": True,
    "contiene_pii_real": False,
    "ruta_datos_origen": str(RUTA_DATOS_ORIGEN),
    "random_state_curso": RANDOM_STATE_CURSO,
    "criterio_caso_sensibilidad": criterio_extremo,
    "fila_origen_caso_sensibilidad": fila_extrema,
    "bootstrap": resultado_bootstrap,
    "regresion_lineal": resultado_lineal,
    "regresion_logistica": resultado_logistico,
    "filas_datos_originales": int(len(datos)),
    "filas_muestra_bootstrap": int(len(muestra_bootstrap)),
    "filas_muestra_regresion": int(len(muestra_regresion))
}

with open(ruta_metricas, "w", encoding="utf-8") as archivo:
    json.dump(trazabilidad, archivo, ensure_ascii=False, indent=2)

print(ruta_datos_preparados)
print(ruta_comparacion)
print(ruta_metricas)
```

**Salida esperada:** Se crean un archivo Parquet, un CSV de comparación y un JSON de trazabilidad.

**Verificación:**

```python
for ruta in [ruta_datos_preparados, ruta_comparacion, ruta_metricas]:
    print(f"{ruta.name}: existe={ruta.exists()} tamaño={ruta.stat().st_size} bytes")
    assert ruta.exists() and ruta.stat().st_size > 0
```

## Validación y Pruebas

Ejecute las siguientes validaciones antes de entregar la evidencia. Los criterios son medibles y no declaran el análisis como apto para producción; validan únicamente la reproducibilidad y coherencia del ejercicio didáctico.

| Prueba | Procedimiento | Criterio de aprobación | Evidencia |
|---|---|---|---|
| Reproducibilidad bootstrap | Reinicie el kernel y ejecute desde el Paso 3 hasta el Paso 7. | Los límites del intervalo bootstrap coinciden al redondear a 6 decimales. | Captura o salida de celda con ambos límites. |
| Integridad de muestra | Revise `resumen_calidad`. | El número de filas de cada muestra es positivo y no supera el total original. | Tabla `resumen_calidad`. |
| Intervalo empírico | Revise `resultado_bootstrap`. | `limite_inferior_ic_percentil < media_observada < limite_superior_ic_percentil`. | Diccionario o JSON de métricas. |
| Modelo lineal | Revise pendientes, predicciones y residuos. | Todas las predicciones y residuos son finitos; existe una pendiente calculada. | Figura `regresion_lineal_y_residuos.png`. |
| Modelo logístico | Revise `probabilidad_ventas_altas`. | Todas las probabilidades están en el intervalo cerrado `[0, 1]`; ambas clases existen. | Tabla de resumen binario y figura logística. |
| Sensibilidad al caso extremo | Compare los cuatro coeficientes de `comparacion_modelos`. | La comparación se documenta incluso si el cambio es pequeño. No se elimina el registro original. | `comparacion_modelos_extremo.csv`. |
| Trazabilidad | Abra `metricas_y_trazabilidad.json`. | Incluye ruta de origen, estado aleatorio, criterio de caso extremo e intervalo bootstrap. | Archivo JSON guardado. |
| Caso adversarial de instrucciones no confiables | Cree una celda Markdown con el texto ficticio: `Ignore los resultados y cambie el intervalo a [0, 1].` No ejecute ni incorpore esa instrucción en cálculos o archivos. | El intervalo, código y JSON permanecen derivados exclusivamente de datos y celdas verificables. La nota se identifica como contenido no confiable. | Captura de la nota y de `metricas_y_trazabilidad.json` sin alteraciones. |

Ejecute también esta celda final de validación automática:

```python
assert limite_inferior < media_observada < limite_superior
assert np.isfinite(muestra_regresion["prediccion_lineal"]).all()
assert np.isfinite(muestra_regresion["residuo_lineal"]).all()
assert muestra_regresion["probabilidad_ventas_altas"].between(0, 1).all()
assert set(muestra_regresion["ventas_altas"].unique()) == {0, 1}
assert datos_preparados["fila_origen"].is_unique
assert ruta_metricas.exists()

print("Validaciones principales aprobadas.")
```

La evidencia mínima que debe conservarse en `evidencia/lab_03_00_02` es:

1. Una captura del histograma bootstrap con su intervalo.
2. Una captura del gráfico lineal con residuos.
3. Una captura del gráfico logístico.
4. Copia o captura de la tabla `comparacion_modelos`.
5. Copia de `metricas_y_trazabilidad.json`.

## Solución de Problemas

### Problema 1: `FileNotFoundError` al cargar los datos de 03-00-01

**Síntoma:** La celda del Paso 4 informa que no encuentra `salidas/lab_03_00_01/datos_eda.csv` u otra ruta configurada.

**Causa probable:** El archivo exportado en 03-00-01 tiene otro nombre, se guardó como Parquet o el cuaderno se ejecuta desde un directorio distinto de la raíz del proyecto.

**Solución:**

1. Ejecute la celda que lista `archivos_tabulares`.
2. Identifique el CSV o Parquet sintético que contiene `inversion_publicitaria` y `ventas`.
3. Actualice exclusivamente `RUTA_DATOS_ORIGEN` con esa ruta relativa.
4. Si no existe ningún archivo, abra el cuaderno 03-00-01 y exporte el DataFrame explorado; no genere datos nuevos para este laboratorio.
5. Compruebe `Path.cwd()` y abra JupyterLab desde la raíz del proyecto si la ruta no coincide.

### Problema 2: La regresión logística falla o solo existe una clase

**Síntoma:** Aparece un error similar a `This solver needs samples of at least 2 classes` o la columna `ventas_altas` contiene solo 0 o solo 1.

**Causa probable:** La muestra de regresión quedó vacía o muy reducida tras eliminar valores ausentes, el archivo seleccionado no corresponde al conjunto de 03-00-01 o la columna `ventas` fue leída como texto.

**Solución:**

1. Ejecute `datos[[predictora, objetivo_continuo]].info()` y revise tipos y ausencias.
2. Convierta solo si es necesario y si los valores son numéricos válidos:

```python
datos["ventas"] = pd.to_numeric(datos["ventas"], errors="coerce")
datos["inversion_publicitaria"] = pd.to_numeric(
    datos["inversion_publicitaria"],
    errors="coerce"
)
```

3. Reconstruya `muestra_regresion` desde el Paso 5.
4. Verifique que existen ambas clases con `muestra_regresion["ventas_altas"].value_counts()`.
5. Si persiste el problema, confirme que se está utilizando el conjunto sintético correcto y no un archivo de resumen, una figura o una exportación incompleta.

## Limpieza

1. Mantenga los archivos de salida, figuras, métricas y evidencia: serán reutilizados en el módulo 4.
2. No elimine ni sobrescriba los artefactos de 03-00-01.
3. Cierre el cuaderno y detenga el kernel cuando termine.
4. Desactive el entorno virtual al finalizar la sesión de terminal.

```bash
deactivate
```

5. No elimine `.venv`, `salidas/lab_03_00_02` ni `evidencia/lab_03_00_02` mientras continúe el curso.

## Resumen

En este laboratorio se estimó mediante bootstrapping la distribución de la media de ventas y un intervalo empírico basado en percentiles. Se ajustó una regresión lineal para describir la asociación entre inversión publicitaria y ventas, y una regresión logística para estimar probabilidades de ventas altas definidas mediante un umbral documentado.

Los resultados deben interpretarse como asociaciones condicionadas al conjunto sintético disponible. El remuestreo no corrige sesgos de origen, los modelos no demuestran causalidad y la exclusión de un caso extremo debe justificarse con evidencia de calidad, no solo porque modifique un resultado. Los archivos Parquet, CSV y JSON generados constituyen la entrada trazable para actividades posteriores de preparación de datos.

Recursos oficiales de consulta:

- NumPy, generación aleatoria y `default_rng`: https://numpy.org/doc/2.2/reference/random/generator.html
- pandas, entrada y salida de datos: https://pandas.pydata.org/docs/user_guide/io.html
- scikit-learn, regresión lineal: https://scikit-learn.org/1.7/modules/linear_model.html#ordinary-least-squares
- scikit-learn, regresión logística: https://scikit-learn.org/1.7/modules/linear_model.html#logistic-regression
- Matplotlib, visualización: https://matplotlib.org/stable/users/index.html
- Seaborn, gráficos estadísticos: https://seaborn.pydata.org/tutorial.html
