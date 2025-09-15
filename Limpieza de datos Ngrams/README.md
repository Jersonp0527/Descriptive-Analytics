
# Limpieza de datos Ngrams

Este proyecto utiliza n-gramas para limpiar y analizar secuencias de texto, permitiendo identificar patrones, errores y duplicados en los datos.

## ¿Cómo funciona?

El script principal divide los textos en n-gramas (subsecuencias de n elementos) y aplica reglas de limpieza para mejorar la calidad de los datos. Puedes ajustar el tamaño de n y las reglas según el caso de uso.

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
