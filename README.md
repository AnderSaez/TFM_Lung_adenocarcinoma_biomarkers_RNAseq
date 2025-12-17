# Detección de biomarcadores de expresión génica en adenocarcinoma de pulmón

**Autor:** Ander Sáez Gilabert  
**Máster:** Bioinformática y Bioestadística  
**Curso:** 2024–2025  

## Descripción
Este repositorio contiene la memoria y el código desarrollado para el Trabajo Fin de Máster titulado:

**“Detección de biomarcadores de expresión génica en adenocarcinoma de pulmón mediante un pipeline reproducible de RNA-seq y validación funcional”**

El trabajo se centra en el análisis diferencial de expresión génica en adenocarcinoma de pulmón utilizando datos públicos de RNA-seq, así como su validación cruzada con un conjunto de datos independiente.

## Contenido del repositorio
- `README.md`: información básica del proyecto.
- `AnderSaezGilabert.TFM.pdf`: memoria completa del Trabajo Fin de Máster.
- `TFM_analysis.Rmd`: código del análisis bioinformático en formato R Markdown.

## Datos
Los datos utilizados en el análisis son públicos y proceden de la base de datos GEO (NCBI):
- GSE81089 (dataset principal)
- GSE40419 (dataset de validación)

Debido a su tamaño, los datos no se incluyen en el repositorio y deben descargarse directamente desde GEO.

## Reproducibilidad
El análisis fue realizado en R (v4.5.1) utilizando paquetes de Bioconductor, y está documentado de forma reproducible en el archivo `TFM_analysis.Rmd`.

## Licencia
Este repositorio se comparte con fines académicos.
