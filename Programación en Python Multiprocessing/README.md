
# Programación en Python Multiprocessing

Este proyecto explora el uso del módulo multiprocessing de Python para ejecutar tareas en paralelo, acelerando el procesamiento de grandes volúmenes de datos o tareas computacionalmente intensivas.

## ¿Cómo funciona?

El script principal divide el trabajo en varios procesos que se ejecutan simultáneamente, aprovechando múltiples núcleos del procesador. Puedes modificar la cantidad de procesos y las tareas para experimentar con diferentes escenarios de concurrencia.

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