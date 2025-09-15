
# Datos sintéticos con Faker

Este proyecto genera datos sintéticos (falsos pero realistas) utilizando la librería Faker de Python. Es útil para pruebas, simulaciones o cuando no se dispone de datos reales.

## ¿Cómo funciona?

El script principal permite crear archivos con datos ficticios de personas, direcciones, correos, etc. Puedes personalizar la cantidad y el tipo de datos generados modificando los parámetros del script.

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