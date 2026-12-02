# Práctica: Preparar un entorno, crear un script con funciones y estructuras, administrar paquetes y manejar errores

## Metadatos

| **Elemento** | **Valor** |
|---|---|
| Duración | 90 minutos |
| Complejidad | Media |
| Nivel de Bloom | Aplicar |

---

## Descripción general

En esta práctica preparará un entorno de trabajo aislado con Python y desarrollará una pequeña aplicación para procesar registros sintéticos de ventas.

A lo largo de la actividad utilizará estructuras de control, listas, tuplas, conjuntos y diccionarios; organizará la lógica mediante funciones y módulos; instalará una dependencia externa con `pip`; y aplicará manejo de excepciones para evitar que un registro incorrecto detenga todo el procesamiento.

El propósito es construir un programa sencillo, organizado y reproducible que permita aplicar las principales habilidades de programación estudiadas en esta sección.

> **Importante:** esta práctica se concentra en fundamentos de programación, organización del código, dependencias y manejo de errores. No se utilizarán bases de datos ni programación orientada a objetos, ya que estos contenidos se abordarán posteriormente en el módulo.

---

## Objetivos de aprendizaje

Al finalizar la práctica, podrá:

- [ ] Crear y activar un entorno virtual de Python.
- [ ] Instalar una dependencia externa mediante `pip`.
- [ ] Registrar las dependencias necesarias en `requirements.txt`.
- [ ] Utilizar listas, tuplas, conjuntos y diccionarios de acuerdo con su propósito.
- [ ] Aplicar condicionales y ciclos para procesar registros.
- [ ] Crear funciones con parámetros y valores de retorno.
- [ ] Separar funcionalidades en módulos e importarlas desde un script principal.
- [ ] Utilizar comprensiones para construir colecciones de forma concisa.
- [ ] Manejar errores específicos mediante `try` y `except`.
- [ ] Aplicar convenciones básicas de PEP 8 y PEP 257.

---

## Prerrequisitos

### Conocimientos requeridos

- Fundamentos de Python.
- Tipos de datos básicos.
- Uso básico de variables y operadores.
- Conceptos básicos de listas, diccionarios y estructuras de control.
- Uso básico de Visual Studio Code.
- Manejo básico de una terminal.

### Software requerido

- Python 3.12.1.
- Visual Studio Code.
- Extensión de Python para Visual Studio Code.
- PowerShell.
- Acceso a Internet para instalar la dependencia requerida.

---

## Resultado esperado

Al finalizar la práctica contará con un proyecto de Python ejecutado desde Visual Studio Code y aislado mediante un entorno virtual.

El programa procesará registros sintéticos de ventas mediante funciones y diferentes estructuras de datos, identificará registros válidos y rechazados, calculará un resumen básico y mostrará los resultados en formato tabular.

Además, el programa continuará ejecutándose aunque encuentre registros incorrectos, registrando el motivo de cada rechazo mediante manejo controlado de excepciones.

La estructura final será similar a la siguiente:

```text
proyecto/
├── .venv/
├── datos/
│   └── ventas.json
├── salidas/
│   └── registros_rechazados.json
├── scripts/
│   ├── utilidades.py
│   └── ventas_app.py
└── requirements.txt
```

---

# Instrucciones paso a paso

## Paso 1. Crear la carpeta del proyecto y abrir Visual Studio Code

**Objetivo:** preparar el directorio de trabajo desde PowerShell y continuar el resto de la práctica dentro de Visual Studio Code.

### Instrucciones

1. Abra **PowerShell**.

2. Navegue hasta la ubicación donde almacenará las prácticas del curso.

3. Cree la carpeta correspondiente a esta práctica:

```powershell
New-Item -ItemType Directory -Path practica_2_1
```

4. Ingrese a la carpeta:

```powershell
Set-Location practica_2_1
```

5. Abra la carpeta actual en Visual Studio Code:

```powershell
code .
```

### Resultado esperado

Visual Studio Code se abre utilizando `practica_2_1` como carpeta raíz del proyecto.

> A partir de este punto, no será necesario continuar trabajando en la ventana externa de PowerShell. Las siguientes instrucciones se realizarán desde Visual Studio Code y su terminal integrada.

---

## Paso 2. Crear y activar el entorno virtual

**Objetivo:** aislar las dependencias de esta práctica para evitar que interfieran con otros proyectos de Python.

### Instrucciones

1. En Visual Studio Code, abra una terminal desde:

**Terminal > New Terminal**

2. Compruebe la versión de Python:

```powershell
python --version
```

La versión esperada para el curso es:

```text
Python 3.12.1
```

3. Cree el entorno virtual:

```powershell
python -m venv .venv
```

4. Active el entorno:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Resultado esperado

La terminal deberá mostrar `(.venv)` al inicio de la línea, por ejemplo:

```text
(.venv) PS C:\...\practica_2_1>
```

### Verificación

Ejecute:

```powershell
python -c "import sys; print(sys.executable)"
```

La ruta mostrada deberá contener:

```text
.venv
```

Esto confirma que Python se está ejecutando desde el entorno virtual del proyecto.

---

## Paso 3. Seleccionar el intérprete de Python en Visual Studio Code

**Objetivo:** asegurar que tanto Visual Studio Code como la terminal utilicen el mismo entorno virtual.

### Instrucciones

1. Presione:

```text
Ctrl + Shift + P
```

2. Busque:

```text
Python: Select Interpreter
```

3. Seleccione el intérprete correspondiente a:

```text
.venv
```

Normalmente aparecerá con una ruta similar a:

```text
.venv\Scripts\python.exe
```

### Resultado esperado

Visual Studio Code utilizará el entorno virtual creado para esta práctica.

---

## Paso 4. Crear la estructura de carpetas

**Objetivo:** organizar los archivos del proyecto de acuerdo con su función.

### Instrucciones

Desde el **Explorador de Visual Studio Code**, cree las siguientes carpetas:

```text
datos
scripts
salidas
```

La estructura deberá verse así:

```text
practica_2_1/
├── .venv/
├── datos/
├── salidas/
└── scripts/
```

### ¿Por qué separar los archivos?

- `datos/`: contiene los archivos que utiliza el programa como entrada.
- `scripts/`: contiene el código Python.
- `salidas/`: almacena archivos generados durante la ejecución.

Esta separación facilita localizar los componentes del proyecto y evita mezclar código, entradas y resultados.

---

## Paso 5. Crear el archivo de dependencias

**Objetivo:** declarar explícitamente una dependencia externa para que el entorno pueda reproducirse posteriormente.

### Instrucciones

1. Desde el Explorador de Visual Studio Code, cree en la raíz del proyecto el archivo:

```text
requirements.txt
```

2. Agregue:

```text
tabulate==0.10.0
```

3. Guarde el archivo.

### ¿Qué significa `==0.10.0`?

Indica que el proyecto utilizará específicamente la versión `0.10.0` del paquete.

Esto permite que otra persona pueda instalar la misma versión y trabajar con un entorno equivalente.

---

## Paso 6. Instalar la dependencia

**Objetivo:** utilizar `pip` para instalar dentro del entorno virtual las dependencias declaradas por el proyecto.

### Instrucciones

En la terminal integrada de Visual Studio Code, compruebe primero que aparece `(.venv)`.

Después ejecute:

```powershell
python -m pip install -r requirements.txt
```

### Verificación

Ejecute:

```powershell
python -m pip show tabulate
```

Deberá aparecer información similar a:

```text
Name: tabulate
Version: 0.10.0
```

### ¿Por qué usamos `python -m pip`?

Esta forma permite ejecutar `pip` utilizando explícitamente el mismo intérprete de Python que está activo.

Así reducimos el riesgo de instalar el paquete accidentalmente en otra instalación de Python.

---

## Paso 7. Crear los datos de entrada

**Objetivo:** disponer de registros sintéticos que permitan practicar estructuras de datos, funciones y manejo de errores.

### Instrucciones

1. Dentro de la carpeta `datos`, cree:

```text
ventas.json
```

2. Agregue:

```json
[
    {
        "id": 101,
        "region": "Norte",
        "importe": 1250.50,
        "estado": "completada"
    },
    {
        "id": 102,
        "region": "Sur",
        "importe": 480.00,
        "estado": "completada"
    },
    {
        "id": 103,
        "region": "Norte",
        "importe": 2100.00,
        "estado": "pendiente"
    },
    {
        "id": 104,
        "region": "Centro",
        "importe": 760.00,
        "estado": "completada"
    },
    {
        "id": "X-105",
        "region": "Sur",
        "importe": 950.00,
        "estado": "completada"
    },
    {
        "id": 106,
        "region": "Oeste",
        "importe": -120.00,
        "estado": "completada"
    }
]
```

### Resultado esperado

El archivo contiene seis registros.

Sin embargo, no todos son válidos:

- `"X-105"` no puede convertirse directamente en un identificador entero.
- El registro `106` contiene un importe negativo.

Estos registros permitirán comprobar posteriormente el manejo de errores.

---

## Paso 8. Crear un módulo de utilidades

**Objetivo:** separar funciones reutilizables del flujo principal del programa.

### Instrucciones

Dentro de `scripts`, cree:

```text
utilidades.py
```

Agregue el siguiente código:

```python
"""Funciones auxiliares para procesar registros de ventas."""

import json
from pathlib import Path


CAMPOS_OBLIGATORIOS = ("id", "region", "importe", "estado")
ESTADOS_PERMITIDOS = {"completada", "pendiente", "cancelada"}


def cargar_ventas(ruta: Path) -> list[dict]:
    """Carga los registros almacenados en un archivo JSON."""
    with ruta.open(encoding="utf-8") as archivo:
        datos = json.load(archivo)

    if not isinstance(datos, list):
        raise ValueError("El archivo debe contener una lista de registros.")

    return datos


def validar_venta(registro: dict) -> dict:
    """Valida y normaliza un registro individual de venta."""
    if not isinstance(registro, dict):
        raise TypeError("El registro debe ser un diccionario.")

    for campo in CAMPOS_OBLIGATORIOS:
        if campo not in registro:
            raise KeyError(f"Falta el campo obligatorio: {campo}")

    identificador = int(registro["id"])

    region = str(registro["region"]).strip()
    if not region:
        raise ValueError("La región no puede estar vacía.")

    importe = float(registro["importe"])
    if importe < 0:
        raise ValueError("El importe no puede ser negativo.")

    estado = str(registro["estado"]).strip().lower()
    if estado not in ESTADOS_PERMITIDOS:
        raise ValueError(f"Estado no permitido: {estado}")

    return {
        "id": identificador,
        "region": region,
        "importe": importe,
        "estado": estado,
    }


def procesar_ventas(registros: list[dict]) -> tuple[list[dict], list[dict]]:
    """Separa los registros válidos de los registros rechazados."""
    validos = []
    rechazados = []

    for posicion, registro in enumerate(registros, start=1):
        try:
            venta = validar_venta(registro)
        except (KeyError, TypeError, ValueError) as error:
            rechazados.append(
                {
                    "posicion": posicion,
                    "registro": registro,
                    "motivo": str(error),
                }
            )
        else:
            validos.append(venta)

    return validos, rechazados


def guardar_rechazados(rechazados: list[dict], ruta: Path) -> None:
    """Guarda los registros rechazados en formato JSON."""
    ruta.write_text(
        json.dumps(rechazados, ensure_ascii=False, indent=4),
        encoding="utf-8",
    )
```

### Resultado esperado

El proyecto ahora contiene un módulo independiente con funciones para:

- cargar datos;
- validar registros;
- procesar varios registros;
- separar registros válidos y rechazados;
- guardar los rechazos.

---

## Paso 9. Identificar las estructuras de datos utilizadas

**Objetivo:** reconocer por qué diferentes estructuras de Python son apropiadas para diferentes necesidades.

Observe estas líneas de `utilidades.py`:

```python
CAMPOS_OBLIGATORIOS = ("id", "region", "importe", "estado")
```

Aquí se utiliza una **tupla** porque representa una colección definida de campos que no necesitamos modificar durante la ejecución.

```python
ESTADOS_PERMITIDOS = {"completada", "pendiente", "cancelada"}
```

Aquí se utiliza un **conjunto** porque interesa comprobar si un estado pertenece o no al grupo de valores permitidos.

En:

```python
validos = []
rechazados = []
```

se utilizan **listas** porque se agregarán elementos durante la ejecución.

Finalmente, cada venta se representa mediante un **diccionario**:

```python
{
    "id": identificador,
    "region": region,
    "importe": importe,
    "estado": estado,
}
```

El diccionario permite relacionar cada valor con una clave descriptiva.

### Resumen

| Estructura | Uso en la práctica |
|---|---|
| Lista | Acumular registros válidos y rechazados |
| Tupla | Definir campos obligatorios |
| Conjunto | Definir valores permitidos sin duplicados |
| Diccionario | Representar cada registro mediante claves y valores |

---

## Paso 10. Crear el programa principal

**Objetivo:** utilizar las funciones del módulo anterior para implementar el flujo completo del programa.

Dentro de `scripts`, cree:

```text
ventas_app.py
```

Agregue:

```python
"""Aplicación principal para procesar registros sintéticos de ventas."""

from pathlib import Path

from tabulate import tabulate

from utilidades import cargar_ventas, guardar_rechazados, procesar_ventas


RAIZ_PROYECTO = Path(__file__).resolve().parent.parent
RUTA_ENTRADA = RAIZ_PROYECTO / "datos" / "ventas.json"
RUTA_RECHAZADOS = RAIZ_PROYECTO / "salidas" / "registros_rechazados.json"


def calcular_resumen(ventas: list[dict]) -> dict:
    """Calcula indicadores básicos de las ventas válidas."""
    importes = [
        venta["importe"]
        for venta in ventas
        if venta["estado"] == "completada"
    ]

    regiones = {venta["region"] for venta in ventas}

    return {
        "registros_validos": len(ventas),
        "ventas_completadas": len(importes),
        "importe_total": sum(importes),
        "regiones": sorted(regiones),
    }


def mostrar_ventas(ventas: list[dict]) -> None:
    """Muestra las ventas válidas en formato tabular."""
    if not ventas:
        print("No existen ventas válidas para mostrar.")
        return

    print("\n--- Ventas válidas ---")

    print(
        tabulate(
            ventas,
            headers="keys",
            tablefmt="github",
            floatfmt=".2f",
        )
    )


def mostrar_resumen(resumen: dict, rechazados: list[dict]) -> None:
    """Muestra el resumen general del procesamiento."""
    print("\n--- Resumen ---")
    print(f"Registros válidos: {resumen['registros_validos']}")
    print(f"Registros rechazados: {len(rechazados)}")
    print(f"Ventas completadas: {resumen['ventas_completadas']}")
    print(f"Importe total completado: {resumen['importe_total']:.2f}")
    print(f"Regiones encontradas: {', '.join(resumen['regiones'])}")


def main() -> None:
    """Ejecuta el flujo principal de procesamiento."""
    try:
        registros = cargar_ventas(RUTA_ENTRADA)
        ventas, rechazados = procesar_ventas(registros)

        guardar_rechazados(rechazados, RUTA_RECHAZADOS)

        resumen = calcular_resumen(ventas)

        mostrar_ventas(ventas)
        mostrar_resumen(resumen, rechazados)

    except FileNotFoundError as error:
        print(f"No se encontró el archivo de entrada: {error}")

    except ValueError as error:
        print(f"El archivo contiene datos inválidos: {error}")

    except OSError as error:
        print(f"No fue posible acceder a un archivo: {error}")


if __name__ == "__main__":
    main()
```

Guarde el archivo.

---

## Paso 11. Analizar las funciones y estructuras utilizadas

**Objetivo:** relacionar el programa con los conceptos de programación estudiados.

### Funciones

Por ejemplo:

```python
def calcular_resumen(ventas: list[dict]) -> dict:
```

La función:

- recibe una lista mediante el parámetro `ventas`;
- procesa la información;
- devuelve un diccionario mediante `return`.

Esto permite separar una tarea específica del resto del programa.

---

### Condicionales

En:

```python
if venta["estado"] == "completada"
```

se evalúa una condición para seleccionar únicamente las ventas completadas.

También se utiliza:

```python
if not ventas:
```

para determinar qué hacer cuando la lista está vacía.

---

### Ciclos

En `utilidades.py`:

```python
for posicion, registro in enumerate(registros, start=1):
```

el programa recorre todos los registros.

`enumerate()` permite obtener simultáneamente:

- la posición del registro;
- el propio registro.

---

### Comprensión de listas

En:

```python
importes = [
    venta["importe"]
    for venta in ventas
    if venta["estado"] == "completada"
]
```

se crea una nueva lista con los importes correspondientes únicamente a las ventas completadas.

Equivale conceptualmente a recorrer las ventas, comprobar su estado y agregar el importe cuando cumple la condición.

---

### Comprensión de conjuntos

En:

```python
regiones = {venta["region"] for venta in ventas}
```

se construye un conjunto con las regiones presentes.

Como los conjuntos no conservan valores duplicados, una región aparecerá una sola vez aunque tenga varias ventas.

---

## Paso 12. Revisar el manejo de excepciones

**Objetivo:** comprender cómo el programa puede responder a errores sin finalizar innecesariamente toda la ejecución.

En `procesar_ventas()` se utiliza:

```python
try:
    venta = validar_venta(registro)
except (KeyError, TypeError, ValueError) as error:
    ...
else:
    validos.append(venta)
```

### Funcionamiento

`try` contiene una operación que puede producir un error:

```python
venta = validar_venta(registro)
```

`except` captura únicamente los errores previstos:

```python
except (KeyError, TypeError, ValueError) as error:
```

Por ejemplo:

- `KeyError`: falta un campo obligatorio.
- `TypeError`: el registro tiene un tipo incorrecto.
- `ValueError`: un valor no puede convertirse o incumple una regla.

`else` se ejecuta únicamente cuando no ocurrió ninguna excepción:

```python
else:
    validos.append(venta)
```

Esto permite que un registro incorrecto sea rechazado mientras los demás continúan procesándose.

> El objetivo no es ocultar los errores, sino detectarlos, registrar su causa y controlar cómo debe responder el programa.

---

## Paso 13. Ejecutar el programa

**Objetivo:** comprobar el funcionamiento integrado del proyecto.

En la terminal integrada de Visual Studio Code, confirme que el entorno virtual continúa activo:

```text
(.venv)
```

Después ejecute:

```powershell
python scripts/ventas_app.py
```

### Resultado esperado

Deberá obtener una tabla similar a:

```text
--- Ventas válidas ---

|   id | region   |   importe | estado     |
|-----:|:---------|----------:|:-----------|
|  101 | Norte    |   1250.50 | completada |
|  102 | Sur      |    480.00 | completada |
|  103 | Norte    |   2100.00 | pendiente  |
|  104 | Centro   |    760.00 | completada |
```

Y posteriormente:

```text
--- Resumen ---
Registros válidos: 4
Registros rechazados: 2
Ventas completadas: 3
Importe total completado: 2490.50
Regiones encontradas: Centro, Norte, Sur
```

### ¿Qué ocurrió con los otros dos registros?

El registro:

```json
"id": "X-105"
```

se rechaza porque:

```python
int("X-105")
```

no puede convertirse en un número entero.

El registro:

```json
"importe": -120.00
```

se rechaza por esta regla:

```python
if importe < 0:
    raise ValueError("El importe no puede ser negativo.")
```

Sin embargo, ninguno de esos errores detiene el procesamiento de las demás ventas.

---

## Paso 14. Revisar los registros rechazados

**Objetivo:** comprobar que los errores detectados durante el procesamiento quedan registrados.

Desde el Explorador de Visual Studio Code, abra:

```text
salidas/registros_rechazados.json
```

El archivo deberá contener dos registros rechazados y el motivo correspondiente.

Por ejemplo:

```json
{
    "posicion": 6,
    "registro": {
        "id": 106,
        "region": "Oeste",
        "importe": -120.0,
        "estado": "completada"
    },
    "motivo": "El importe no puede ser negativo."
}
```

### Resultado esperado

El programa no elimina silenciosamente los registros incorrectos.

En su lugar:

1. detecta el problema;
2. conserva el registro original;
3. almacena el motivo del rechazo;
4. continúa procesando los demás registros.

---

## Paso 15. Comprobar el manejo de un archivo inexistente

**Objetivo:** observar cómo una excepción permite controlar un error relacionado con archivos.

En `ventas_app.py`, localice temporalmente:

```python
RUTA_ENTRADA = RAIZ_PROYECTO / "datos" / "ventas.json"
```

Cambie únicamente el nombre del archivo por:

```python
RUTA_ENTRADA = RAIZ_PROYECTO / "datos" / "ventas_inexistentes.json"
```

Ejecute:

```powershell
python scripts/ventas_app.py
```

### Resultado esperado

En lugar de mostrar un traceback completo y finalizar sin explicación, el programa mostrará un mensaje similar a:

```text
No se encontró el archivo de entrada: ...
```

Esto ocurre debido a:

```python
except FileNotFoundError as error:
    print(f"No se encontró el archivo de entrada: {error}")
```

### Importante

Después de realizar la prueba, restaure la ruta original:

```python
RUTA_ENTRADA = RAIZ_PROYECTO / "datos" / "ventas.json"
```

Guarde nuevamente el archivo.

---

## Paso 16. Revisar módulos e importaciones

**Objetivo:** reconocer cómo Python permite dividir un programa en archivos reutilizables.

La práctica utiliza dos módulos propios:

```text
utilidades.py
ventas_app.py
```

`utilidades.py` contiene funciones reutilizables.

`ventas_app.py` importa esas funciones mediante:

```python
from utilidades import cargar_ventas, guardar_rechazados, procesar_ventas
```

También se utilizan módulos de la biblioteca estándar:

```python
import json
from pathlib import Path
```

y una dependencia externa:

```python
from tabulate import tabulate
```

### Diferencia

| Tipo | Ejemplo | Procedencia |
|---|---|---|
| Módulo propio | `utilidades` | Creado durante la práctica |
| Biblioteca estándar | `json`, `pathlib` | Incluida con Python |
| Paquete externo | `tabulate` | Instalado mediante `pip` |

Esta separación permite organizar mejor programas que empiezan a crecer.

---

## Paso 17. Revisar las convenciones de estilo

**Objetivo:** identificar algunas convenciones de PEP 8 y PEP 257 utilizadas en el proyecto.

### Variables y funciones

Se utiliza `snake_case`:

```python
cargar_ventas
procesar_ventas
guardar_rechazados
calcular_resumen
```

### Constantes

Se utilizan nombres en mayúsculas:

```python
CAMPOS_OBLIGATORIOS
ESTADOS_PERMITIDOS
RAIZ_PROYECTO
RUTA_ENTRADA
```

### Sangría

El código utiliza cuatro espacios para cada nivel de indentación.

### Docstrings

Las funciones incluyen cadenas que explican su propósito:

```python
def calcular_resumen(ventas: list[dict]) -> dict:
    """Calcula indicadores básicos de las ventas válidas."""
```

Esto permite documentar directamente el comportamiento de las funciones.

---

# Validación de la práctica

Antes de finalizar, compruebe los siguientes elementos:

| **Criterio** | **Resultado esperado** |
|---|---|
| Entorno virtual | `.venv` creado y activo |
| Intérprete | VS Code utiliza Python de `.venv` |
| Dependencia | `tabulate==0.10.0` instalada |
| Dependencias declaradas | Existe `requirements.txt` |
| Módulo propio | Existe `scripts/utilidades.py` |
| Script principal | Existe `scripts/ventas_app.py` |
| Lista | Se utiliza para registros válidos y rechazados |
| Tupla | Se utiliza para campos obligatorios |
| Conjunto | Se utiliza para estados y regiones |
| Diccionario | Se utiliza para representar registros |
| Condicionales | Se utilizan para validar y seleccionar datos |
| Ciclos | Se recorren los registros de entrada |
| Funciones | Se utilizan parámetros y valores de retorno |
| Comprensiones | Se generan importes y regiones |
| Excepciones | Se capturan errores específicos |
| Registros válidos | 4 |
| Registros rechazados | 2 |
| Ventas completadas | 3 |
| Importe total | 2490.50 |
| Archivo de rechazo | `salidas/registros_rechazados.json` |
| PEP 8 | Nombres y sangría consistentes |
| PEP 257 | Funciones documentadas mediante docstrings |

---

# Solución de problemas

## Problema 1. PowerShell no permite activar `.venv`

Si al ejecutar:

```powershell
.\.venv\Scripts\Activate.ps1
```

PowerShell muestra un error relacionado con la ejecución de scripts, ejecute:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Después vuelva a activar:

```powershell
.\.venv\Scripts\Activate.ps1
```

La modificación se aplica únicamente a la terminal actual.

---

## Problema 2. `ModuleNotFoundError: No module named 'tabulate'`

Compruebe que el entorno virtual está activo.

La terminal debe comenzar con:

```text
(.venv)
```

Después ejecute:

```powershell
python -m pip install -r requirements.txt
```

Compruebe la instalación:

```powershell
python -m pip show tabulate
```

---

## Problema 3. Visual Studio Code utiliza otro intérprete

Presione:

```text
Ctrl + Shift + P
```

Seleccione:

```text
Python: Select Interpreter
```

y elija:

```text
.venv\Scripts\python.exe
```

Después abra una nueva terminal integrada.

---

## Problema 4. No se encuentra `ventas.json`

Compruebe que la estructura sea:

```text
practica_2_1/
├── datos/
│   └── ventas.json
├── scripts/
│   ├── utilidades.py
│   └── ventas_app.py
```

No coloque `ventas.json` dentro de `scripts`.

---

# Limpieza

No elimine los archivos generados durante esta práctica.

Conserve:

```text
datos/ventas.json
salidas/registros_rechazados.json
scripts/utilidades.py
scripts/ventas_app.py
requirements.txt
```

Si continuará trabajando con el mismo proyecto durante el módulo, también puede conservar `.venv`.

Para desactivar el entorno virtual al finalizar la sesión:

```powershell
deactivate
```

---

# Resumen

En esta práctica preparó un entorno virtual de Python y configuró Visual Studio Code para utilizarlo. También declaró e instaló una dependencia externa mediante `pip` y `requirements.txt`.

Posteriormente desarrolló una aplicación organizada en módulos y funciones que utilizó listas, tuplas, conjuntos y diccionarios para representar y procesar información. El programa aplicó condicionales, ciclos y comprensiones para validar registros y generar un resumen.

Finalmente, implementó manejo específico de excepciones para controlar errores de archivos y registros incorrectos sin detener innecesariamente toda la ejecución.

Estos elementos proporcionan una base para continuar posteriormente con programación orientada a objetos y trabajo con bases de datos.

---

# Práctica: Crear clases de registros y exportación, reutilizar métodos y verificar igualdad de objetos

## Metadatos

| Campo | Valor |
|---|---|
| Duration | 60 minutos |
| Complejidad | Media |
| Nivel de Bloom | Aplicar |

### Descripción general

En esta práctica, el participante aplicará los principios de la programación orientada a objetos (POO) en Python mediante el desarrollo de una aplicación para representar, administrar y exportar registros de ventas.

A través de la creación de clases y objetos, implementará constructores, atributos, métodos y mecanismos de encapsulación para controlar el acceso y la modificación de los datos. Asimismo, utilizará clases abstractas, herencia, composición y polimorfismo para desarrollar componentes reutilizables que permitan exportar información en diferentes formatos.

Finalmente, comprobará las diferencias entre identidad e igualdad de objetos y aplicará el concepto de duck typing para reconocer cómo Python permite utilizar objetos con comportamientos compatibles, independientemente de su clase.

### Objetivos de aprendizaje

Al finalizar esta práctica, el participante será capaz de:

- Crear clases y objetos en Python para representar registros de datos.
- Implementar constructores, atributos de clase, atributos de instancia y métodos.
- Aplicar mecanismos de encapsulación para controlar el acceso y la modificación de los atributos de un objeto.
- Utilizar propiedades y setters para validar los valores asignados a los atributos.
- Diferenciar la identidad de un objeto de su igualdad mediante los operadores `is` y `==`.
- Implementar los métodos especiales `__eq__` y `__repr__` para personalizar la comparación y representación de objetos.
- Aplicar la herencia y la sobrescritura de métodos para reutilizar y especializar código.
- Implementar clases abstractas para establecer comportamientos comunes entre diferentes clases.
- Utilizar la composición y el polimorfismo para integrar componentes con diferentes responsabilidades.
- Aplicar duck typing para utilizar objetos que proporcionen comportamientos compatibles.
- Generar archivos CSV y JSON mediante clases exportadoras reutilizables.

### Prerrequisitos

Antes de iniciar esta práctica, el participante deberá:

- Haber revisado los contenidos de las secciones 2.1 y 2.2 del capítulo 2.
- Haber realizado preferentemente la práctica 2.1.
- Contar con el entorno de desarrollo de Python correctamente instalado y configurado.
- Tener permisos para crear carpetas, archivos y entornos virtuales en el equipo.
- Tener acceso a la terminal integrada de Visual Studio Code.

No es necesario conservar los archivos generados durante la práctica 2.1, ya que esta actividad se desarrolla en un proyecto independiente.

### Conocimientos requeridos

- Sintaxis básica de Python.
- Variables, constantes y tipos de datos.
- Operadores lógicos, relacionales y de comparación.
- Estructuras de control condicionales y repetitivas.
- Listas, tuplas, conjuntos y diccionarios.
- Definición de funciones, parámetros y valores de retorno.
- Creación e importación de módulos de Python.
- Manejo de excepciones mediante `try`, `except` y `raise`.
- Fundamentos de lectura y escritura de archivos CSV y JSON.
- Creación y activación de entornos virtuales.
- Uso básico de Visual Studio Code y comandos de PowerShell.

### Software requerido

| Software o componente | Versión o especificación | Propósito |
|---|---|---|
| Sistema operativo | Windows 10 u 11 | Entorno de trabajo. |
| Python | 3.12.1 | Desarrollo y ejecución de los programas. |
| Visual Studio Code | Versión estable | Creación, edición y ejecución de los archivos de Python. |
| Extensión Python para Visual Studio Code | Microsoft | Selección del intérprete y soporte para el desarrollo en Python. |
| PowerShell | Disponible en Windows y en la terminal integrada de Visual Studio Code | Creación del directorio de trabajo, activación del entorno virtual y ejecución de comandos. |
| `venv` | Incluido en Python | Creación de un entorno virtual independiente. |
| `abc` | Biblioteca estándar de Python | Implementación de clases y métodos abstractos. |
| `csv` | Biblioteca estándar de Python | Exportación de registros en formato CSV. |
| `json` | Biblioteca estándar de Python | Exportación de registros en formato JSON. |
| `pathlib` | Biblioteca estándar de Python | Administración de rutas y archivos. |

**Nota:** Esta práctica no requiere la instalación de paquetes externos mediante `pip`, debido a que todos los módulos utilizados forman parte de la biblioteca estándar de Python.

### Resultado esperado

Al finalizar la práctica, el participante contará con una aplicación funcional desarrollada bajo el paradigma de programación orientada a objetos, organizada en módulos independientes y con responsabilidades claramente definidas.

La aplicación permitirá representar registros de ventas mediante objetos, validar los valores de sus atributos, controlar el acceso a la información interna y comprobar la identidad e igualdad de diferentes instancias.

Asimismo, el participante habrá implementado una clase abstracta de exportación y clases especializadas que reutilizan y sobrescriben métodos para generar archivos en diferentes formatos. Mediante la composición, el polimorfismo y el duck typing, comprobará que es posible incorporar nuevos comportamientos de exportación sin modificar la lógica principal que administra los registros.

Como evidencia de la ejecución, se obtendrán los siguientes archivos:

- `registros.py`: módulo que contiene la definición de la clase que representa los registros de ventas.
- `exportadores.py`: módulo que contiene la clase base abstracta y las clases especializadas de exportación.
- `ventas_app.py`: programa principal que integra las clases y verifica su funcionamiento.
- `ventas.csv`: archivo con tres registros de ventas exportados en formato CSV.
- `ventas.json`: archivo con los mismos tres registros de ventas exportados en formato JSON.

Adicionalmente, en la terminal integrada de Visual Studio Code se visualizarán los resultados de las comprobaciones de identidad, igualdad, encapsulación, polimorfismo y duck typing.

El participante comprobará que la información original se conserva durante las operaciones de exportación y que la programación orientada a objetos facilita la reutilización, organización, mantenimiento y ampliación del código en aplicaciones de procesamiento de datos.

## Instrucciones Paso a Paso

### Paso 1: Crear la carpeta del proyecto y abrir Visual Studio Code (4 minutos)

**Objetivo:** Preparar un espacio de trabajo independiente.

**Instrucciones:** Abre Windows PowerShell, ubícate en la carpeta donde guardas tus prácticas y ejecuta:

```powershell
New-Item -ItemType Directory -Path practica_2_2
Set-Location practica_2_2
code .
```

A partir de este momento, realiza todas las actividades en VS Code. Abre Terminal > New Terminal y comprueba que el perfil sea PowerShell.

**Resultado esperado:** VS Code muestra la carpeta `practica_2_2` y la terminal integrada está ubicada en ella.

### Paso 2: Preparar el entorno virtual (5 minutos)

**Objetivo:** Aislar el intérprete del proyecto y reutilizar el procedimiento aprendido en la práctica 2.1.

En la terminal integrada ejecuta:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys; print(sys.executable)"
```

La versión esperada es Python 3.12.1. En VS Code, abre la paleta con `Ctrl+Shift+P`, selecciona `Python: Select Interpreter` y elige `.venv\Scripts\python.exe`.

**Resultado esperado:** La terminal muestra `(.venv)` y la ruta del intérprete pertenece al entorno virtual. 

### Paso 3: Organizar los archivos (3 minutos)

**Objetivo:** Separar las clases del programa que las utiliza y de sus resultados.

Desde el Explorador de VS Code, crea las carpetas `scripts` y `salidas`. Dentro de `scripts`, crea los archivos `registros.py`, `exportadores.py` y `ventas_app.py`.

```text
practica_2_2/
├── .venv/
├── scripts/
│   ├── registros.py
│   ├── exportadores.py
│   └── ventas_app.py
└── salidas/
```

**Resultado esperado:** La estructura está lista para desarrollar las clases.

### Paso 4: Crear la clase RegistroVenta (10 minutos)

**Objetivo:** Definir atributos de clase e instancia, constructor, propiedades, métodos y representaciones de objetos.

En `scripts/registros.py`, escribe y guarda:

```python
"""Clases para representar y administrar registros de ventas."""

from math import isfinite


class RegistroVenta:
    """Representa una venta identificada por un ID único."""

    moneda = "MXN"

    def __init__(self, identificador, region, importe):
        self.identificador = identificador
        self.region = region
        self.importe = importe

    @property
    def importe(self):
        """Devuelve el importe almacenado."""
        return self._importe

    @importe.setter
    def importe(self, nuevo_valor):
        """Valida el importe antes de almacenarlo."""
        valor = float(nuevo_valor)
        if not isfinite(valor) or valor < 0:
            raise ValueError("El importe debe ser finito y no negativo.")
        self._importe = valor

    def a_diccionario(self):
        """Devuelve una representación del registro para exportarlo."""
        return {
            "id": self.identificador,
            "region": self.region,
            "importe": self.importe,
            "moneda": self.moneda,
        }

    def __eq__(self, otro):
        if not isinstance(otro, RegistroVenta):
            return NotImplemented
        return self.identificador == otro.identificador

    def __repr__(self):
        return (
            f"RegistroVenta(id={self.identificador!r}, "
            f"region={self.region!r}, importe={self.importe:.2f})"
        )
```

Identifica `moneda` como atributo de clase; `identificador`, `region` y `_importe` como atributos de instancia. Observa que `self.importe = importe` invoca el setter incluso durante la construcción. `_importe` indica uso interno por convención, no privacidad estricta.

**Resultado esperado:** Una clase capaz de representar ventas, validar importes y definir igualdad por identificador. Dos ventas con el mismo ID representan la misma venta lógica, aunque sus demás valores difieran.

### Paso 5: Crear objetos y verificar identidad, igualdad y encapsulación (8 minutos)

**Objetivo:** Comprobar el comportamiento de la clase antes de integrarla con otras.

En `scripts/ventas_app.py`, escribe:

```python
from registros import RegistroVenta

venta1 = RegistroVenta(101, "Norte", 1250.50)
venta2 = RegistroVenta(101, "Norte", 1250.50)
venta3 = RegistroVenta(102, "Sur", 480)
alias = venta1

print(venta1)
print("Mismo ID:", venta1 == venta2)
print("Mismo objeto:", venta1 is venta2)
print("Alias del objeto:", venta1 is alias)
print("ID diferente:", venta1 == venta3)

venta1.importe = 1300
print("Importe actualizado:", venta1.importe)

try:
    venta1.importe = -50
except ValueError as error:
    print("Error controlado:", error)

print("Importe conservado:", venta1.importe)
```

En la terminal integrada ejecuta:

```powershell
python scripts/ventas_app.py
```

**Resultado esperado:**

```text
RegistroVenta(id=101, region='Norte', importe=1250.50)
Mismo ID: True
Mismo objeto: False
Alias del objeto: True
ID diferente: False
Importe actualizado: 1300.0
Error controlado: El importe debe ser finito y no negativo.
Importe conservado: 1300.0
```

Explica por qué `==` devuelve `True` para dos objetos distintos y por qué el importe anterior se conserva cuando la validación falla.

### Paso 6: Crear una clase base y exportadores especializados (10 minutos)

**Objetivo:** Aplicar herencia, clases abstractas, reutilización y sobrescritura de métodos.

En `scripts/exportadores.py`, escribe:

```python
"""Exportadores de registros en diferentes formatos."""

import csv
import json
from abc import ABC, abstractmethod
from pathlib import Path


class Exportador(ABC):
    """Define la interfaz común de los exportadores."""

    def __init__(self, carpeta):
        self.carpeta = Path(carpeta)
        self.carpeta.mkdir(parents=True, exist_ok=True)

    def ruta_archivo(self, nombre):
        """Construye una ruta reutilizable por las clases hijas."""
        return self.carpeta / nombre

    @abstractmethod
    def exportar(self, registros):
        """Exporta los registros y devuelve la ruta generada."""


class ExportadorCSV(Exportador):
    def __init__(self, carpeta):
        super().__init__(carpeta)

    def exportar(self, registros):
        ruta = self.ruta_archivo("ventas.csv")
        with ruta.open("w", encoding="utf-8", newline="") as archivo:
            escritor = csv.DictWriter(
                archivo, fieldnames=["id", "region", "importe", "moneda"]
            )
            escritor.writeheader()
            escritor.writerows(registros)
        return ruta


class ExportadorJSON(Exportador):
    def __init__(self, carpeta):
        super().__init__(carpeta)

    def exportar(self, registros):
        ruta = self.ruta_archivo("ventas.json")
        with ruta.open("w", encoding="utf-8") as archivo:
            json.dump(registros, archivo, ensure_ascii=False, indent=4)
        return ruta
```

Identifica la relación «es un»: cada exportador especializado es un `Exportador`. Ambos reutilizan `ruta_archivo()` y el constructor base mediante `super()`, pero implementan `exportar()` de forma diferente. `ABC` y `@abstractmethod` impiden instanciar una clase que no implemente el método abstracto.

**Resultado esperado:** Dos clases concretas que comparten una interfaz y exportan registros en formatos distintos.

### Paso 7: Aplicar composición y polimorfismo (8 minutos)

**Objetivo:** Organizar objetos que colaboran sin depender de un formato específico.

Al final de `scripts/registros.py`, fuera de la clase anterior, agrega:

```python


class ReporteVentas:
    """Administra registros y delega su exportación."""

    def __init__(self, registros, exportador):
        self._registros = list(registros)
        self.exportador = exportador

    @property
    def registros(self):
        return self._registros.copy()

    def total_registros(self):
        return len(self._registros)

    def generar(self):
        datos = [registro.a_diccionario() for registro in self._registros]
        return self.exportador.exportar(datos)
```

`ReporteVentas` tiene un exportador (composición en el sentido de colaboración por objetos). No necesita saber si este escribe CSV o JSON. La propiedad `registros` devuelve una copia superficial de la lista: protege su estructura, pero no impide modificar los objetos contenidos.

Reemplaza el contenido completo de `scripts/ventas_app.py` por:

```python
"""Programa principal de exportación de ventas."""

from pathlib import Path

from registros import RegistroVenta, ReporteVentas
from exportadores import ExportadorCSV, ExportadorJSON


def main():
    carpeta = Path(__file__).resolve().parent.parent / "salidas"
    ventas = [
        RegistroVenta(101, "Norte", 1250.50),
        RegistroVenta(102, "Sur", 480),
        RegistroVenta(104, "Centro", 760),
    ]

    exportadores = [ExportadorCSV(carpeta), ExportadorJSON(carpeta)]
    for exportador in exportadores:
        reporte = ReporteVentas(ventas, exportador)
        ruta = reporte.generar()
        print(f"{ruta.name}: {reporte.total_registros()} registros")

    copia = reporte.registros
    copia.clear()
    print("Registros internos conservados:", reporte.total_registros())


if __name__ == "__main__":
    main()
```

Ejecuta:

```powershell
python scripts/ventas_app.py
```

**Resultado esperado:**

```text
ventas.csv: 3 registros
ventas.json: 3 registros
Registros internos conservados: 3
```

### Paso 8: Revisar los archivos exportados (4 minutos)

**Objetivo:** Verificar que el mismo conjunto de objetos puede producir diferentes formatos.

Abre `salidas/ventas.csv` desde el Explorador de VS Code. Debe contener:

```csv
id,region,importe,moneda
101,Norte,1250.5,MXN
102,Sur,480.0,MXN
104,Centro,760.0,MXN
```

Abre `salidas/ventas.json`. Debe contener:

```json
[
    {"id": 101, "region": "Norte", "importe": 1250.5, "moneda": "MXN"},
    {"id": 102, "region": "Sur", "importe": 480.0, "moneda": "MXN"},
    {"id": 104, "region": "Centro", "importe": 760.0, "moneda": "MXN"}
]
```

La indentación real del JSON será más extensa; los valores deben coincidir.

**Resultado esperado:** Dos archivos con los mismos tres registros y cuatro campos.

### Paso 9: Comprobar duck typing (5 minutos)

**Objetivo:** Verificar que una clase puede colaborar con `ReporteVentas` sin heredar de `Exportador`, siempre que implemente el comportamiento esperado.

Agrega al final de `scripts/exportadores.py`:

```python


class ExportadorSimulado:
    """Simula una exportación sin escribir archivos."""

    def exportar(self, registros):
        return f"Simulación: {len(registros)} registros recibidos"
```

En `scripts/ventas_app.py`, agrega `ExportadorSimulado` a la importación de exportadores:

```python
from exportadores import ExportadorCSV, ExportadorJSON, ExportadorSimulado
```

Dentro de `main()`, después de la última instrucción `print()` y antes del bloque `if __name__`, agrega con cuatro espacios de indentación:

```python
    simulacion = ReporteVentas(ventas, ExportadorSimulado())
    print(simulacion.generar())
```

Ejecuta nuevamente:

```powershell
python scripts/ventas_app.py
```

**Resultado esperado:** Además de los mensajes anteriores, aparece:

```text
Simulación: 3 registros recibidos
```

El simulador no genera un archivo. Funciona porque ofrece el método `exportar()` esperado por `ReporteVentas`. No se agrega al ciclo que utiliza `ruta.name`, ya que devuelve un texto y no una ruta.

## Verificar el aprendizaje (3 minutos)

**Objetivo:** Confirmar que se comprendió la organización del código mediante objetos.

Responde:

1. ¿Qué diferencia existe entre un atributo de clase y uno de instancia?
2. ¿Por qué se utiliza un setter para validar el importe?
3. ¿Por qué dos objetos distintos pueden ser iguales mediante `==`?
4. ¿Qué código reutilizan los exportadores concretos de la clase base?
5. ¿Por qué `ReporteVentas` puede utilizar un nuevo exportador sin cambiar su método `generar()`?

Conserva los archivos del proyecto. Si has terminado, ejecuta `deactivate` en la terminal integrada.

## Resultados esperados de la práctica

Al finalizar, el participante habrá desarrollado una solución en Python basada en programación orientada a objetos que representa registros de ventas mediante clases con atributos, constructores, propiedades y métodos reutilizables. Habrá comprobado la diferencia entre identidad e igualdad, validado atributos mediante encapsulación y utilizado herencia, composición, polimorfismo y duck typing para separar la administración de registros de su exportación.

Como evidencia, deberá conservar los tres scripts de Python y los archivos `ventas.csv` y `ventas.json`, cada uno con tres registros equivalentes.

## Solución de problemas

- Si PowerShell bloquea la activación, y la política de la organización lo permite, ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` y vuelve a activar el entorno. No modifica permanentemente la política del equipo.
- Si aparece `ModuleNotFoundError`, comprueba los nombres de los archivos y ejecuta `python scripts/ventas_app.py` desde la raíz del proyecto.
- Si aparece `IndentationError`, revisa que los métodos pertenezcan a sus clases y que el código de `main()` tenga cuatro espacios de indentación.
- Si no puedes escribir el CSV, cierra el archivo en Excel u otra aplicación que pueda bloquearlo y vuelve a ejecutar el programa.


---

# Práctica: Ejecutar consultas, CRUD y JOIN, conectar Python con SQLite, convertir tipos y usar consultas parametrizadas

## Metadatos

| Elemento | Valor |
|---|---|
| Duración | 150 minutos |
| Complejidad | Media |
| Nivel de Bloom | Aplicar |

### Descripción general

El participante construirá una base SQLite inicial de clientes y la extenderá con productos y pedidos relacionados. Utilizará SQL desde Python para consultar, modificar y combinar datos, calcular indicadores comerciales y recuperar resultados de manera segura. Finalmente utilizará SQLAlchemy y pandas para conectar los resultados SQL con el flujo de análisis de datos.

### Objetivos de aprendizaje

- Crear tablas relacionadas mediante claves primarias y foráneas.
- Ejecutar consultas, filtros, operaciones CRUD y diferentes JOIN.
- Aplicar agregaciones, CTE y funciones de ventana para resolver preguntas comerciales.
- Identificar afinidades SQLite y equivalencias de tipos con Python.
- Recuperar filas con sqlite3, controlar transacciones y utilizar parámetros posicionales y nombrados.
- Prevenir inyección SQL mediante parametrización, validación y acceso de solo lectura.
- Ejecutar consultas con SQLAlchemy y recuperar resultados en un DataFrame con pandas.

### Prerrequisitos

- Haber revisado las secciones 2.1, 2.2 y 2.3 del capítulo 2.
- Contar con Python y VS Code configurados y permisos de escritura local.
- Se recomienda haber realizado las prácticas 2.1 y 2.2; no se requieren sus archivos.

### Conocimientos requeridos

- Variables, tipos, listas, tuplas, diccionarios, funciones, módulos y excepciones en Python.
- Uso de entornos virtuales y terminal PowerShell.
- Fundamentos de tablas relacionales, claves, consultas SQL y operaciones CRUD revisados en la sección 2.3.

### Software requerido

| Componente | Versión o especificación |
|---|---|
| Windows | 10 u 11 |
| Python | 3.12.1 |
| Visual Studio Code | Versión estable, extensión Python de Microsoft |
| PowerShell | Externo para crear carpeta y abrir VS Code; integrado para el resto |
| sqlite3, pathlib, contextlib, datetime | Biblioteca estándar de Python |
| SQLite | Motor incluido con Python; mínimo 3.39 para RIGHT y FULL JOIN |
| SQLAlchemy | 2.0.36 |
| pandas | 2.2.3 |

Se requieren acceso a Internet o paquetes disponibles localmente para instalar las dependencias. No se necesita servidor de bases de datos ni instalar SQLite por separado.

### Resultado esperado

Una base `datos/ventas.db` con clientes, productos y pedidos relacionados; scripts reproducibles de consultas, CRUD, JOIN, CTE, ventanas, conversiones y seguridad; y un archivo `salidas/facturacion_clientes.csv` generado desde una consulta SQL mediante pandas. El participante comprobará que las operaciones de prueba no alteran los datos iniciales y que las consultas parametrizadas interpretan entradas como valores, no como instrucciones SQL.


## Instrucciones Paso a Paso

### Paso 1: Crear el proyecto y abrir VS Code (5 min)

**Objetivo:** Preparar un directorio independiente.

En PowerShell externo, desde la ubicación donde guardas tus prácticas:

```powershell
New-Item -ItemType Directory -Path practica_2_3
Set-Location practica_2_3
code .
```

A partir de aquí utiliza exclusivamente VS Code. Abre Terminal > New Terminal y comprueba que el perfil sea PowerShell y la ruta termine en `practica_2_3`.

**Resultado esperado:** Proyecto abierto en VS Code.

### Paso 2: Configurar el entorno (10 min)

**Objetivo:** Aislar las dependencias y comprobar la versión del motor.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys, sqlite3; print(sys.executable); print(sqlite3.sqlite_version)"
```

Selecciona el intérprete `.venv\Scripts\python.exe` mediante Ctrl+Shift+P > Python: Select Interpreter. Si PowerShell bloquea la activación y la política de tu organización lo permite, ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` y vuelve a activar.

Crea `requirements.txt` en la raíz desde el explorador de VS Code:

```text
SQLAlchemy==2.0.36
pandas==2.2.3
```

```powershell
python -m pip install -r requirements.txt
python -m pip check
python -c "import pandas, sqlalchemy; print(pandas.__version__, sqlalchemy.__version__)"
```

**Resultado esperado:** Python 3.12.1, intérprete dentro de `.venv`, SQLite 3.39 o superior, pandas 2.2.3 y SQLAlchemy 2.0.36. Si SQLite es anterior a 3.39, consulta al instructor antes de continuar.

### Paso 3: Organizar archivos y preparar la conexión (5 min)

**Objetivo:** Centralizar la ruta, habilitar claves foráneas y cerrar correctamente conexiones.

Crea las carpetas `datos`, `scripts` y `salidas` desde el explorador. Crea `scripts/conexion.py`:

```python
import sqlite3
from pathlib import Path
from contextlib import closing

RAIZ = Path(__file__).resolve().parent.parent
BD = RAIZ / "datos" / "ventas.db"


def conectar(solo_lectura=False):
    """Abre una conexión local con integridad referencial habilitada."""
    if solo_lectura:
        conexion = sqlite3.connect(BD.as_uri() + "?mode=ro", uri=True)
    else:
        conexion = sqlite3.connect(BD)
    conexion.execute("PRAGMA foreign_keys = ON")
    return closing(conexion)
```

**Resultado esperado:** Módulo reutilizable. `closing` cierra la conexión; `with conexion` confirma o revierte transacciones, pero por sí solo no cierra la conexión sqlite3.

### Paso 4: Crear y extender la base de datos (15 min)

**Objetivo:** Crear una tabla inicial de clientes y extenderla con productos y pedidos.

**Instrucciones:** En el explorador de VS Code, crea `scripts/crear_bd.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

with conectar() as con, con:
    con.execute("""CREATE TABLE IF NOT EXISTS clientes (
        cliente_id INTEGER PRIMARY KEY, nombre TEXT NOT NULL,
        ciudad TEXT NOT NULL, telefono TEXT)""")
    con.execute("""CREATE TABLE IF NOT EXISTS productos (
        producto_id INTEGER PRIMARY KEY, nombre TEXT NOT NULL,
        categoria TEXT NOT NULL, precio REAL NOT NULL CHECK(precio >= 0))""")
    con.execute("""CREATE TABLE IF NOT EXISTS pedidos (
        pedido_id INTEGER PRIMARY KEY,
        cliente_id INTEGER NOT NULL REFERENCES clientes(cliente_id),
        producto_id INTEGER NOT NULL REFERENCES productos(producto_id),
        fecha_pedido TEXT NOT NULL, 
        total REAL NOT NULL CHECK(total >= 0),
        estado TEXT NOT NULL CHECK(estado IN ('completado','pendiente','cancelado')))""")
    con.executemany("INSERT OR IGNORE INTO clientes VALUES (?,?,?,?)", [
        (1,'Ana','Norte',None), (2,'Luis','Sur','5550102'),
        (3,'Eva','Norte','5550103'), (4,'Omar','Centro',None),
        (5,'Luz','Sur',None)])
    con.executemany("INSERT OR IGNORE INTO productos VALUES (?,?,?,?)", [
        (1,'Monitor','Tecnologia',600), (2,'Teclado','Tecnologia',200),
        (3,'Mouse','Tecnologia',100), (4,'Silla','Oficina',400),
        (5,'Mesa','Oficina',500), (6,'Lampara','Oficina',150)])
    con.executemany("INSERT OR IGNORE INTO pedidos VALUES (?,?,?,?,?,?)", [
        (101,1,1,'2026-01-05',600,'completado'),
        (102,1,2,'2026-02-05',400,'completado'),
        (103,2,4,'2026-01-10',400,'completado'),
        (104,2,5,'2026-02-10',500,'completado'),
        (105,3,3,'2026-02-15',100,'pendiente'),
        (106,3,1,'2026-03-01',600,'completado'),
        (107,1,3,'2026-03-02',100,'completado'),
        (108,2,2,'2026-03-03',200,'cancelado'),
        (109,5,4,'2026-03-04',400,'pendiente')])
    for tabla in ('clientes','productos','pedidos'):
        print(tabla, con.execute(f"SELECT COUNT(*) FROM {tabla}").fetchone()[0])
```

```powershell
python scripts/crear_bd.py
```

**Resultado esperado:** `clientes 5`, `productos 6`, `pedidos 9`. La lista de nombres de tabla es fija y no proviene del usuario. Los importes representan totales de pedidos; no necesariamente coinciden con el precio unitario. Reejecutar no duplica claves existentes; no restaura modificaciones previas.

### Paso 5: Consultar y filtrar registros (10 min)

**Objetivo:** Practicar SELECT, WHERE, operadores y NULL.

**Instrucciones:** En el explorador de VS Code, crea `scripts/consultas.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

consultas = {
    'Columnas': "SELECT cliente_id,nombre,ciudad FROM clientes ORDER BY cliente_id",
    'AND': "SELECT pedido_id,total FROM pedidos WHERE total >= 400 AND estado='completado' ORDER BY pedido_id",
    'OR y NOT': "SELECT cliente_id FROM clientes WHERE (ciudad='Norte' OR ciudad='Sur') AND NOT nombre='Luis' ORDER BY cliente_id",
    'IN': "SELECT pedido_id FROM pedidos WHERE estado IN ('pendiente','cancelado') ORDER BY pedido_id",
    'BETWEEN': "SELECT pedido_id FROM pedidos WHERE total BETWEEN 400 AND 500 ORDER BY pedido_id",
    'LIKE': "SELECT nombre FROM clientes WHERE nombre LIKE 'A%'",
    'NULL': "SELECT nombre FROM clientes WHERE telefono IS NULL ORDER BY cliente_id",
    'No NULL': "SELECT nombre FROM clientes WHERE telefono IS NOT NULL ORDER BY cliente_id",
    'DISTINCT': "SELECT DISTINCT ciudad FROM clientes ORDER BY ciudad"
}
with conectar(True) as con:
    for titulo, sql in consultas.items():
        print(titulo, con.execute(sql).fetchall())
```

```powershell
python scripts/consultas.py
```

**Resultado esperado:** AND: 101, 102, 103, 104, 106; OR y NOT: 1, 3, 5; IN: 105, 108, 109; BETWEEN: 102, 103, 104, 109; LIKE: Ana; NULL: Ana, Omar, Luz; No NULL: Luis, Eva. Explica que NULL no equivale a cero ni a texto vacío.

### Paso 6: Ejecutar CRUD y transacciones (12 min)

**Objetivo:** Insertar, consultar, actualizar y eliminar un cliente de prueba sin alterar los datos iniciales.

**Instrucciones:** En el explorador de VS Code, crea `scripts/crud.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
import sqlite3
from conexion import conectar

with conectar() as con:
    with con:
        con.execute("INSERT INTO clientes VALUES (?,?,?,?)", (99,'Prueba','Norte',None))
        print('INSERT:', con.execute("SELECT nombre,ciudad FROM clientes WHERE cliente_id=99").fetchone())
        con.execute("UPDATE clientes SET ciudad=? WHERE cliente_id=?", ('Sur',99))
        print('UPDATE:', con.execute("SELECT ciudad FROM clientes WHERE cliente_id=99").fetchone())
        con.execute("DELETE FROM clientes WHERE cliente_id=?", (99,))
        print('DELETE:', con.execute("SELECT COUNT(*) FROM clientes WHERE cliente_id=99").fetchone()[0])
    try:
        with con:
            con.execute("INSERT INTO clientes VALUES (?,?,?,?)", (98,'Temporal','Sur',None))
            con.execute("INSERT INTO pedidos VALUES (?,?,?,?,?,?)", (999,999,1,'2026-03-01',100,'completado'))
    except sqlite3.IntegrityError:
        print('Transaccion revertida por clave foranea invalida')
    print('Cliente temporal:', con.execute("SELECT COUNT(*) FROM clientes WHERE cliente_id=98").fetchone()[0])
    print('Clientes finales:', con.execute("SELECT COUNT(*) FROM clientes").fetchone()[0])
```

```powershell
python scripts/crud.py
```

**Resultado esperado:** INSERT: Prueba, Norte; UPDATE: Sur; DELETE: 0; cliente temporal: 0; clientes finales: 5. La segunda transacción revierte ambas operaciones. Antes de UPDATE o DELETE reales, verificar el WHERE con SELECT y contar filas afectadas.

### Paso 7: Combinar tablas mediante JOIN (15 min)

**Objetivo:** Comparar INNER, LEFT, RIGHT, FULL OUTER y CROSS JOIN, y detectar registros sin relación.

**Instrucciones:** En el explorador de VS Code, crea `scripts/joins.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

consultas = {
    'INNER': "SELECT c.nombre,p.pedido_id FROM clientes c INNER JOIN pedidos p ON c.cliente_id=p.cliente_id ORDER BY p.pedido_id",
    'LEFT': "SELECT c.nombre,p.pedido_id FROM clientes c LEFT JOIN pedidos p ON c.cliente_id=p.cliente_id ORDER BY c.cliente_id,p.pedido_id",
    'RIGHT': "SELECT c.nombre,p.pedido_id FROM pedidos p RIGHT JOIN clientes c ON c.cliente_id=p.cliente_id ORDER BY c.cliente_id,p.pedido_id",
    'FULL': "SELECT c.nombre,p.pedido_id FROM clientes c FULL OUTER JOIN pedidos p ON c.cliente_id=p.cliente_id ORDER BY c.cliente_id,p.pedido_id",
    'CROSS': "SELECT COUNT(*) FROM clientes CROSS JOIN productos",
    'Sin pedidos': "SELECT c.nombre FROM clientes c LEFT JOIN pedidos p ON c.cliente_id=p.cliente_id WHERE p.pedido_id IS NULL",
    'Sin ventas completadas': "SELECT c.nombre FROM clientes c LEFT JOIN pedidos p ON c.cliente_id=p.cliente_id AND p.estado='completado' WHERE p.pedido_id IS NULL ORDER BY c.cliente_id",
    'Tres tablas': "SELECT p.pedido_id,c.nombre,pr.nombre,p.total FROM pedidos p JOIN clientes c ON p.cliente_id=c.cliente_id JOIN productos pr ON p.producto_id=pr.producto_id ORDER BY p.pedido_id"
}
with conectar(True) as con:
    for titulo, sql in consultas.items():
        filas = con.execute(sql).fetchall()
        print(titulo, len(filas), filas)
```

```powershell
python scripts/joins.py
```

**Resultado esperado:** INNER y tres tablas: 9 filas; LEFT, RIGHT y FULL: 10 filas; CROSS: 30 combinaciones; sin pedidos: Omar; sin ventas completadas: Omar y Luz. RIGHT y FULL coinciden aquí con LEFT porque las claves foráneas impiden pedidos huérfanos. Cambia temporalmente el filtro de estado del ON al WHERE y observa cómo desaparecen clientes sin coincidencia; restaura el código.

### Paso 8: Agrupar y ordenar resultados (12 min)

**Objetivo:** Calcular facturación y aplicar el orden lógico de una consulta.

**Instrucciones:** En el explorador de VS Code, crea `scripts/agregaciones.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

with conectar(True) as con:
    sql = """
    SELECT c.nombre, COUNT(p.pedido_id) AS pedidos,
           COALESCE(SUM(p.total),0) AS facturacion
    FROM clientes c LEFT JOIN pedidos p
      ON c.cliente_id=p.cliente_id AND p.estado='completado'
    GROUP BY c.cliente_id,c.nombre
    ORDER BY facturacion DESC,c.cliente_id
    """
    print('Todos:', con.execute(sql).fetchall())
    sql = """
    SELECT c.nombre, SUM(p.total) AS facturacion
    FROM clientes c JOIN pedidos p ON c.cliente_id=p.cliente_id
    WHERE p.estado='completado'
    GROUP BY c.cliente_id,c.nombre
    HAVING SUM(p.total)>=1000
    ORDER BY facturacion DESC LIMIT 10
    """
    print('Mayor gasto:', con.execute(sql).fetchall())
    print('Indicadores:', con.execute("""SELECT COUNT(*),SUM(total),AVG(total),MIN(total),MAX(total)
        FROM pedidos WHERE estado='completado'""").fetchone())
```

```powershell
python scripts/agregaciones.py
```

**Resultado esperado:** Ana 1100, Luis 900, Eva 600, Omar 0, Luz 0. Mayor gasto: Ana. Indicadores: 6 pedidos, suma 2600, promedio aproximado 433.33, mínimo 100 y máximo 600. Identifica el orden FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. COUNT(p.pedido_id) no cuenta NULL.

### Paso 9: Convertir tipos SQL y Python (8 min)

**Objetivo:** Comprobar afinidades y convertir fechas, números y valores nulos.

**Instrucciones:** En el explorador de VS Code, crea `scripts/tipos.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from datetime import date
from conexion import conectar

with conectar(True) as con:
    fila = con.execute("""SELECT p.pedido_id,p.total,p.fecha_pedido,c.telefono,
        CAST(p.total AS INTEGER), CAST(p.pedido_id AS TEXT),
        CAST(1 AS INTEGER), CAST('ABC' AS BLOB)
        FROM pedidos p JOIN clientes c ON p.cliente_id=c.cliente_id
        WHERE p.pedido_id=101""").fetchone()
    for valor in fila:
        print(repr(valor), type(valor).__name__)
    fecha = date.fromisoformat(fila[2])
    print(fecha, type(fecha).__name__, fecha.isoformat())
    print('Afinidades:', con.execute('PRAGMA table_info(pedidos)').fetchall())
    print('Tipos reales:', con.execute("SELECT typeof(total),typeof(fecha_pedido) FROM pedidos WHERE pedido_id=101").fetchone())
```

```powershell
python scripts/tipos.py
```

**Resultado esperado:** INTEGER → int; REAL → float; TEXT → str; NULL → None; BLOB → bytes. SQLite almacena fechas ISO como TEXT en este esquema; `date.fromisoformat` devuelve date. Los booleanos suelen representarse como INTEGER 0/1; SQLite no posee un tipo booleano o fecha dedicado. NUMERIC es una afinidad, no un tipo Python único. REAL se usa aquí con fines didácticos; para dinero exacto en producción conviene almacenar centavos enteros.

### Paso 10: Construir CTE (10 min)

**Objetivo:** Separar cálculos en etapas mediante WITH y CTE encadenadas.

**Instrucciones:** En el explorador de VS Code, crea `scripts/cte.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

with conectar(True) as con:
    sql = """
    WITH ventas_por_cliente AS (
        SELECT cliente_id,SUM(total) AS gasto FROM pedidos
        WHERE estado='completado' GROUP BY cliente_id
    ) SELECT cliente_id,gasto FROM ventas_por_cliente
      WHERE gasto>=1000 ORDER BY gasto DESC
    """
    print('Clientes:', con.execute(sql).fetchall())
    sql = """
    WITH ventas_mensuales AS (
        SELECT strftime('%Y-%m',fecha_pedido) AS mes,SUM(total) AS ingresos
        FROM pedidos WHERE estado='completado' GROUP BY mes
    ), promedio AS (SELECT AVG(ingresos) AS media FROM ventas_mensuales)
    SELECT mes,ingresos,media FROM ventas_mensuales CROSS JOIN promedio ORDER BY mes
    """
    print('Meses:', con.execute(sql).fetchall())
```

```powershell
python scripts/cte.py
```

**Resultado esperado:** Cliente 1: 1100. Enero 1000, febrero 900, marzo 700; promedio mensual 866.67 aproximadamente. La CTE existe solo durante la consulta.

### Paso 11: Aplicar funciones de ventana (15 min)

**Objetivo:** Numerar pedidos, clasificar productos y calcular acumulados y variaciones sin colapsar filas.

**Instrucciones:** En el explorador de VS Code, crea `scripts/ventanas.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from conexion import conectar

with conectar(True) as con:
    sql = """
    SELECT cliente_id,pedido_id,ROW_NUMBER() OVER (
        PARTITION BY cliente_id ORDER BY fecha_pedido,pedido_id) AS numero
    FROM pedidos ORDER BY cliente_id,numero
    """
    print('Numeracion:', con.execute(sql).fetchall())
    sql = """
    WITH resumen AS (
        SELECT pr.producto_id,pr.nombre,pr.categoria,COALESCE(SUM(p.total),0) AS ventas
        FROM productos pr LEFT JOIN pedidos p
          ON pr.producto_id=p.producto_id AND p.estado='completado'
        GROUP BY pr.producto_id,pr.nombre,pr.categoria
    ), ranking AS (
        SELECT *,DENSE_RANK() OVER (PARTITION BY categoria ORDER BY ventas DESC) AS posicion
        FROM resumen
    ) SELECT categoria,nombre,ventas,posicion FROM ranking
      WHERE posicion<=3 ORDER BY categoria,posicion,nombre
    """
    print('Ranking:', con.execute(sql).fetchall())
    sql = """
    WITH mensual AS (
        SELECT strftime('%Y-%m',fecha_pedido) AS mes,SUM(total) AS ingresos
        FROM pedidos WHERE estado='completado' GROUP BY mes
    ) SELECT mes,ingresos,
        SUM(ingresos) OVER (ORDER BY mes ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS acumulado,
        ingresos-LAG(ingresos) OVER (ORDER BY mes) AS variacion
      FROM mensual ORDER BY mes
    """
    print('Ventanas:', con.execute(sql).fetchall())
```

```powershell
python scripts/ventanas.py
```

**Resultado esperado:** 9 pedidos numerados por cliente. Ranking Tecnología: Monitor 1200, Teclado 400, Mouse 100; Oficina: Mesa 500, Silla 400, Lampara 0. Acumulados: 1000, 1900, 2600; variaciones: None, -100, -200. LAG devuelve NULL cuando no existe periodo anterior. DENSE_RANK comparte posición en empates; para comprobarlo cambia temporalmente ORDER BY ventas DESC a ORDER BY (ventas > 0) DESC y observa posiciones compartidas; restaura la consulta.

### Paso 12: Parametrizar y proteger consultas (13 min)

**Objetivo:** Usar parámetros, validar entradas, recuperar filas y comprobar acceso de solo lectura.

**Instrucciones:** En el explorador de VS Code, crea `scripts/seguridad.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
import sqlite3
from conexion import conectar

with conectar(True) as con:
    ciudad = 'Norte'
    if not ciudad.strip() or len(ciudad)>50:
        raise ValueError('Ciudad invalida')
    sql = 'SELECT nombre FROM clientes WHERE ciudad=? ORDER BY cliente_id'
    cursor = con.execute(sql, (ciudad,))
    print('Primera:', cursor.fetchone())
    print('Restantes:', cursor.fetchall())
    sql = """SELECT pedido_id,total FROM pedidos
        WHERE estado=:estado AND total>=:minimo ORDER BY total DESC,pedido_id"""
    minimo = 400
    if minimo < 0:
        raise ValueError('Importe invalido')
    for fila in con.execute(sql, {'estado':'completado','minimo':minimo}):
        print(fila)
    entrada = "Norte' OR 1=1 --"
    print('Entrada literal:', con.execute('SELECT nombre FROM clientes WHERE ciudad=?', (entrada,)).fetchall())
    try:
        con.execute('UPDATE clientes SET ciudad=? WHERE cliente_id=?', ('Sur',1))
    except sqlite3.OperationalError:
        print('Escritura bloqueada: conexion de solo lectura')
```

```powershell
python scripts/seguridad.py
```

**Resultado esperado:** Primera Ana, restantes Eva; pedidos 101, 106, 104, 102, 103 (orden por total y clave); entrada literal: []; escritura bloqueada. No ejecutar concatenaciones inseguras. Los parámetros protegen valores, no nombres de tablas; estos deben seleccionarse de una lista permitida. En producción no mostrar errores internos al usuario y aplicar permisos mínimos.

### Paso 13: Consultar con SQLAlchemy (8 min)

**Objetivo:** Crear un motor y ejecutar SQL parametrizado mediante text y mappings.

**Instrucciones:** En el explorador de VS Code, crea `scripts/motor.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
from sqlalchemy import create_engine, text
from sqlalchemy.engine import URL
from conexion import BD

motor = create_engine(URL.create('sqlite', database=str(BD)))
try:
    with motor.connect() as con:
        consulta = text('SELECT cliente_id,nombre,ciudad FROM clientes WHERE ciudad=:ciudad ORDER BY nombre')
        for fila in con.execute(consulta, {'ciudad':'Norte'}).mappings():
            print(fila['cliente_id'],fila['nombre'],fila['ciudad'])
finally:
    motor.dispose()
```

```powershell
python scripts/motor.py
```

**Resultado esperado:** 1 Ana Norte y 3 Eva Norte. SQLAlchemy permite configurar otros motores mediante URL y controlador apropiados; no se instala ni conecta otro servidor en esta práctica. En sistemas reales usar variables de entorno para credenciales; el motor no garantiza que todo SQL sea portable.

### Paso 14: Recuperar resultados con pandas (7 min)

**Objetivo:** Cargar el resultado de SQL en un DataFrame sin adelantar análisis estadístico.

**Instrucciones:** En el explorador de VS Code, crea `scripts/exportar.py`, pega el código y guarda con Ctrl+S. Desde la terminal integrada PowerShell, ejecuta desde la raíz del proyecto:

Contenido del archivo:

```python
import pandas as pd
from conexion import conectar, RAIZ

sql = """SELECT c.nombre,COALESCE(SUM(p.total),0) AS facturacion
FROM clientes c LEFT JOIN pedidos p
ON c.cliente_id=p.cliente_id AND p.estado=?
GROUP BY c.cliente_id,c.nombre ORDER BY facturacion DESC,c.cliente_id"""
with conectar(True) as con:
    df = pd.read_sql_query(sql, con, params=('completado',))
print(df.to_string(index=False))
print('Dimensiones:', df.shape)
ruta = RAIZ / 'salidas' / 'facturacion_clientes.csv'
df.to_csv(ruta,index=False,encoding='utf-8')
print(ruta.name)
```

```powershell
python scripts/exportar.py
```


**Resultado esperado:** DataFrame de 5 filas y 2 columnas; Ana 1100, Luis 900, Eva 600, Omar 0, Luz 0. CSV con encabezados nombre,facturacion y cinco registros. SQL realiza los cálculos; pandas solo recupera y exporta.

### Paso 15: Verificar resultados y finalizar (5 min)

**Objetivo:** Comprobar integridad y conservar evidencias.

```powershell
python -c "import sqlite3; from contextlib import closing; c=sqlite3.connect('datos/ventas.db'); print(c.execute('PRAGMA integrity_check').fetchall()); print(c.execute('PRAGMA foreign_key_check').fetchall()); c.close()"
Get-Content salidas/facturacion_clientes.csv
```

```powershell
deactivate
```

## Verificar el aprendizaje
Responde:

1. ¿Por qué WHERE se ejecuta antes de HAVING? 
2. ¿Qué diferencia hay entre LEFT e INNER JOIN? 
3. ¿Por qué una ventana conserva filas? 
4. ¿Qué diferencia existe entre cerrar una conexión y confirmar una transacción? 
5. ¿Por qué los parámetros evitan interpretar valores como SQL?

## Resultados esperados de la práctica

`[('ok',)]`, `[]` y cinco filas de datos en el CSV. Conserva los scripts, la base y el CSV. Si necesitas reiniciar, cierra las conexiones y renombra la base desde el explorador antes de ejecutar nuevamente el paso 4; no borres una base real. Puedes crear una copia local de la base cerrada como respaldo.

## Solución de problemas
Realiza las siguientes comprobaciones desde la terminal integrada de PowerShell en VS Code, ubicada en la raíz de `practica_2_3`. Guarda los archivos antes de ejecutar los scripts.

### 1. PowerShell no permite activar el entorno virtual

**Error:** `PSSecurityException` o mensaje indicando que la ejecución de scripts está deshabilitada.

**Solución:** Si las políticas de tu organización lo permiten, habilita la ejecución únicamente para la sesión actual:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Si no tienes autorización para cambiar esta política, consulta al instructor. No modifiques las políticas globales del equipo.

### 2. Python no utiliza el entorno virtual correcto

**Error:** No aparece `(.venv)` o se utiliza otro intérprete.

**Solución:** Comprueba la ruta y la versión:

```powershell
Get-Location
python --version
python -c "import sys; print(sys.executable)"
```

Selecciona `Python: Select Interpreter` desde la paleta de comandos de VS Code (`Ctrl+Shift+P`) y elige `.venv\Scripts\python.exe`. Activa el entorno en la terminal actual si es necesario.

### 3. No se encuentra pandas o SQLAlchemy

**Error:** `ModuleNotFoundError: No module named 'pandas'` o `No module named 'sqlalchemy'`.

**Solución:** Con el entorno virtual activo, ejecuta:

```powershell
python -m pip install -r requirements.txt
python -m pip check
python -c "import pandas, sqlalchemy; print(pandas.__version__, sqlalchemy.__version__)"
```

Si falla la descarga, verifica la conexión a Internet y las restricciones de red. No cambies las versiones fijadas sin consultar al instructor.

### 4. No se encuentra un script o el módulo conexion

**Error:** `can't open file` o `ModuleNotFoundError: No module named 'conexion'`.

**Solución:** Verifica que estás en la raíz del proyecto y que los archivos se encuentran dentro de `scripts`:

```powershell
Get-Location
Get-ChildItem scripts
```

Ejecuta los archivos como se indica en la práctica, por ejemplo:

```powershell
python scripts/consultas.py
```

### 5. No existe la base de datos o alguna tabla

**Error:** `unable to open database file` o `no such table: clientes`.

**Solución:** Verifica que existe la carpeta `datos` y que ejecutaste correctamente el paso 4:

```powershell
python scripts/crear_bd.py
Get-ChildItem datos
```

Debe existir `ventas.db`. Revisa también que `conexion.py` apunte a la base de esta práctica.

### 6. RIGHT JOIN o FULL OUTER JOIN no funcionan

**Error:** Mensaje de sintaxis o de operación JOIN no admitida.

**Solución:** Comprueba la versión de SQLite que utiliza Python:

```powershell
python -c "import sqlite3; print(sqlite3.sqlite_version)"
```

Se requiere SQLite 3.39.0 o superior. Si la versión es inferior, consulta al instructor para utilizar una distribución de Python compatible y recrear el entorno virtual. No instales `sqlite3` mediante pip.

### 7. Se produce un error de integridad

**Error:** `sqlite3.IntegrityError`, `UNIQUE constraint failed` o `FOREIGN KEY constraint failed`.

**Solución:** Comprueba que los identificadores no estén duplicados y que los clientes y productos referenciados existan. No desactives las claves foráneas. En el paso de CRUD, algunos errores de integridad se provocan intencionalmente para comprobar la validación y la reversión de transacciones; si el programa los captura y continúa, el comportamiento es esperado.

### 8. La base de datos está bloqueada o es de solo lectura

**Error:** `database is locked` o `attempt to write a readonly database`.

**Solución:** Cierra otros programas o conexiones que estén utilizando `ventas.db` y vuelve a ejecutar el script. Para operaciones de escritura, utiliza la conexión normal definida en `conexion.py`, no la conexión de solo lectura. En el paso de seguridad, el rechazo de una escritura sobre la conexión de solo lectura es intencional.

### 9. Una consulta SQL genera un error de sintaxis o de parámetros

**Error:** `near ...: syntax error` o `Incorrect number of bindings supplied`.

**Solución:** Compara la consulta con el código original, revisa comillas, paréntesis, nombres de columnas y la correspondencia entre los marcadores `?` o parámetros nombrados y sus valores. Recuerda que una tupla de un elemento se escribe, por ejemplo, `('completado',)`. No sustituyas los parámetros por concatenaciones de texto.

### 10. No se genera el archivo CSV o los resultados son diferentes

**Solución:** Comprueba que existe la carpeta `salidas`, cierra el CSV si está abierto en Excel y ejecuta:

```powershell
python scripts/exportar.py
Get-Content salidas/facturacion_clientes.csv
```

Se esperan cinco registros de clientes y dos columnas. La facturación total esperada es 2600.00. Si los datos fueron modificados durante las pruebas, cierra las conexiones, conserva una copia de la base y sigue el procedimiento de reinicio del paso 15 antes de repetir las actividades. No elimines una base de datos real.


### Referencias

- https://docs.python.org/3.12/library/sqlite3.html
- https://www.sqlite.org/lang_select.html
- https://www.sqlite.org/windowfunctions.html
- https://docs.sqlalchemy.org/en/20/
- https://pandas.pydata.org/docs/reference/api/pandas.read_sql_query.html

