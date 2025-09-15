# Descriptive-Analytics

Repositorio de proyectos y recursos para el análisis descriptivo de datos en Python.

## Descripción

Este repositorio agrupa ejercicios, scripts y ejemplos prácticos de análisis, limpieza, visualización y manipulación de datos, abarcando técnicas y librerías fundamentales en ciencia de datos.


## Estructura del repositorio y subproyectos

Cada carpeta corresponde a un tema o práctica específica. Dentro de cada una encontrarás un [`README`](#) con detalles y ejemplos de uso.

- [`Hola mundo`](./Hola%20mundo/README.md): Ejemplo básico de "Hola Mundo" en Python.
- [`Python csv2json`](./Python%20csv2json/README.md): Conversión de archivos CSV a JSON.
- [`Datos sinteticos con Faker`](./Datos%20sinteticos%20con%20Faker/README.md): Generación de datos sintéticos con la librería Faker.
- [`Tokenizacion de texto`](./Tokenizacion%20de%20texto/README.md): Técnicas de tokenización de texto.
- [`Limpieza de texto Fingerprint`](./Limpieza%20de%20texto%20Fingerprint/README.md): Normalización y limpieza de texto con técnicas de fingerprinting.
- [`Limpieza de datos Ngrams`](./Limpieza%20de%20datos%20Ngrams/README.md): Limpieza y procesamiento de datos usando n-gramas.
- [`Subconjunto de datos en Pandas`](./Subconjunto%20de%20datos%20en%20Pandas/README.md): Selección y filtrado de subconjuntos de datos con pandas.
- [`Agrupamiento y Filtrado en Pandas`](./Agrupamiento%20y%20Filtrado%20en%20Pandas/README.md): Técnicas de agrupamiento y filtrado de datos usando pandas.
- [`Analisis de datos con pandas`](./Analisis%20de%20datos%20con%20pandas/README.md): Análisis exploratorio y descriptivo con pandas.
- [`Wordcount con Pandas`](./Wordcount%20con%20Pandas/README.md): Conteo de palabras en textos usando pandas.
- [`Visualizacion de precios de bolsa`](./Visualizacion%20de%20precios%20de%20bolsa/README.md): Visualización de series de precios bursátiles.
- [`Manipulación de datos con ChatGPT`](./Manipulaci%C3%B3n%20de%20datos%20con%20ChatGPT/README.md): Ejercicios de manipulación de datos asistidos por IA.
- [`Matplotlib networkx`](./Matplotlib%20networkx/README.md): Visualización de grafos y redes con Matplotlib y NetworkX.
- [`Worldmap en Folium`](./Worldmap%20en%20Folium/README.md): Visualización de mapas interactivos con Folium.
- [`Consultas SQL en Mapreduce`](./Consultas%20SQL%20en%20Mapreduce/README.md): Ejecución de consultas tipo SQL usando MapReduce en Python.
- [`Programación en python Mapreduce`](./Programaci%C3%B3n%20en%20python%20Mapreduce/README.md): Implementación de MapReduce en Python.
- [`Programación en Python Multiprocessing`](./Programaci%C3%B3n%20en%20Python%20Multiprocessing/README.md): Procesamiento paralelo y concurrencia en Python.
- [`Sqlite webapp`](./Sqlite%20webapp/README.md): Aplicación web simple con base de datos SQLite.

## Instalación general

Cada subproyecto es independiente y contiene su propio `requirements.txt` y scripts de instalación. Para cualquier carpeta:

### En Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
setup
```

### En MacOS y Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
source setup.sh
```

## Ejecución de pruebas

En cada subproyecto puedes ejecutar:

```bash
pytest
```

## Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request para sugerencias o mejoras.

## Licencia

Este proyecto está bajo la Licencia MIT.