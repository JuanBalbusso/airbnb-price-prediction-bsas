# 📂 Data

[🇬🇧 English](#english) · [🇦🇷 Español](#español)

---

## English

### Source

This project uses data from **[Inside Airbnb](http://insideairbnb.com/)** — an independent, non-commercial project that provides publicly available Airbnb listing data.

- **City:** Buenos Aires, Argentina
- **Total listings:** 23,729
- **Original features:** 65 columns (property characteristics, host info, availability, reviews)

### Files

| File | Description |
|---|---|
| `listings.csv` | Main dataset with all listing details and prices |
| `calendar.csv` | Daily availability and price data per listing (used to engineer `avg_calendar_price`) |

### ⚠️ Note on Data Leakage

The `avg_calendar_price` variable — computed from the calendar file — is derived from the price itself. It was included in the initial analysis but identified as a **data leakage** risk during feature importance evaluation. In a production scenario, this variable would not be available for a brand-new listing.

### Data not included in this repository

The raw CSV files are not committed to this repository due to file size. You can download the Buenos Aires dataset directly from:
👉 [http://insideairbnb.com/get-the-data/](http://insideairbnb.com/get-the-data/)

---

## Español

### Fuente

Este proyecto utiliza datos de **[Inside Airbnb](http://insideairbnb.com/)** — un proyecto independiente y no comercial que proporciona datos públicos de listings de Airbnb.

- **Ciudad:** Buenos Aires, Argentina
- **Total de listings:** 23.729
- **Features originales:** 65 columnas (características del inmueble, información del host, disponibilidad, reseñas)

### Archivos

| Archivo | Descripción |
|---|---|
| `listings.csv` | Dataset principal con todos los detalles de listings y precios |
| `calendar.csv` | Disponibilidad diaria y precios por listing (usado para construir `avg_calendar_price`) |

### ⚠️ Nota sobre Data Leakage

La variable `avg_calendar_price` — calculada a partir del archivo de calendario — está derivada del precio mismo. Fue incluida en el análisis inicial pero identificada como un riesgo de **data leakage** durante la evaluación de importancia de features. En un escenario productivo, esta variable no estaría disponible para un listing completamente nuevo.

### Datos no incluidos en este repositorio

Los archivos CSV crudos no están subidos al repositorio por su tamaño. Podés descargar el dataset de Buenos Aires directamente desde:
👉 [http://insideairbnb.com/get-the-data/](http://insideairbnb.com/get-the-data/)
