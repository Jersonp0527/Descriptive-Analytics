
# Limpieza de texto Fingerprint

Este proyecto aplica la técnica de fingerprinting para normalizar y limpiar textos, facilitando la detección de duplicados y la comparación eficiente de cadenas.

## ¿Cómo funciona?

El script principal transforma textos eliminando mayúsculas, espacios, signos y ordenando palabras, generando una "huella" única para cada entrada. Es útil en tareas de deduplicación y limpieza de datos textuales.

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
