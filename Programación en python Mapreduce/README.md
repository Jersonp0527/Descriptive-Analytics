
# Programación en python Mapreduce

Este proyecto muestra cómo implementar el paradigma MapReduce en Python para procesar y analizar grandes volúmenes de datos de manera distribuida.

## ¿Cómo funciona?

El script principal divide el procesamiento de datos en dos fases: mapeo (transformación) y reducción (agregación). Puedes modificar las funciones de map y reduce para adaptarlas a distintos problemas de análisis de datos.

# Configuración en MacOS y Linux

Ejecute los siguientes comandos en el terminal:

```bash
python3 -m venv .venv
source .venv/bin/activate
source setup.sh
```

# Configuración en Windows

Ejecute los siguientes comandos en el terminal:

```bash
python3 -m venv .venv
.venv\Scripts\activate
setup
```

# Ejecución de pruebas

Ejecute el siguiente comando en el terminal:

```bash
pytest
```