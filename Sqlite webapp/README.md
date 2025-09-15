
# Sqlite webapp

Este proyecto implementa una aplicación web sencilla que utiliza una base de datos SQLite para almacenar y consultar información, ideal para aprender conceptos básicos de desarrollo web y bases de datos.

## ¿Cómo funciona?

El script principal levanta un servidor web (por ejemplo, con Flask) que permite interactuar con la base de datos SQLite a través de formularios o endpoints. Puedes modificar el modelo de datos y las rutas para adaptarlo a tus necesidades.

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
