
# Consultas SQL en Mapreduce

Este proyecto implementa la ejecución de consultas tipo SQL sobre grandes volúmenes de datos utilizando el paradigma MapReduce en Python.

## ¿Cómo funciona?

El script principal simula operaciones SQL (como SELECT, GROUP BY, etc.) dividiendo el procesamiento en fases de mapeo y reducción, lo que permite escalar el análisis a conjuntos de datos grandes. Puedes modificar las consultas y los datos de entrada para experimentar con diferentes escenarios.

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