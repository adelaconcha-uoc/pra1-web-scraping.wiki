# pra1-web-scraping wiki

Explica las carpetas y ficheros utilizados para este práctica:
## Readme.md
Es un markdown que contiene la descripción de la práctica

## notebooks
Carpeta con los notebooks de Python

### coronavirus_ws_to_csv.ipynb
Notebook con ejemplo de extracción y finaliza en envío a fichero.csv

### coronavirus_ws_to_db.ipynb
Notebook con ejemplo de extracción y finaliza en envío a base de datos (PostgreSQL)

## script
Carpeta con script de Python utilizado para actualizar cada minuto la base de datos y posterior visualización en Dashboard

### coronavirus_ws.py
Script de Python (Python3) que hace el web scraping y envía los datos a un dataframe y posteriormente escribe en una tabla en una base de datos en PostgreSQL.

## csv
Carpeta que contiene ficheros csv ejemplo a partir del dataframe que se puede obtener, esto es solo un ejemplo y no está actualizado en tiempo real.

### covid19_cases_by_country.csv
Contiene un ejemplo en formato CSV de la tabla obtenida de la web

### countries.csv
Contiene un fichero obtenido de fuentes públicas con la relación país continente/región y códigos de 2 letras para la localización.