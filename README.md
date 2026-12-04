# Relación entre circunferencia de cintura y glucosa

- **Curso:** Sistematización y Métodos Estadísticos
- **Actividad:** LRPD 3

## Descripción
Análisis reproducible en R de la asociación entre la circunferencia de cintura (cm) y la glucosa en sangre (mg/dL). Incluye:

- Exploración descriptiva de los datos
- Regresión lineal simple (glucosa ~ circunferencia de cintura), con errores estándar robustos HC3
- Prueba t de glucosa por sexo
- ANOVA de glucosa por tabaquismo

## Integrantes
- Ariana (@aricastr1406-cloud): datos y exploración
- Valentina (@manriquevalentina02-alt): modelo y pruebas
- Yamile (@sanchezsalvadorc2-spec): repositorio
- Renzo (@renzorojas0701-boop): informe

## Estructura del repositorio
```
├── README.md                          Descripción del proyecto y cómo reproducirlo
├── analisis.qmd                       Documento reproducible (código y comentarios)
├── analisis.html                      Versión compilada del análisis
├── data/
│   └── s09_circunf_glucosa.csv        Base de datos asignada
├── resultados/
│   └── figuras/
│       ├── histograma_glucosa.png
│       ├── Distribución de glucosa.jpeg
│       ├── dispersion_glucosa_cintura.png
│       ├── figura_modelo.png          Figura del modelo final
│       ├── supuesto.jpeg              Evaluación de supuestos del modelo
│       ├── D. de glucosa según sexo.jpeg
│       ├── boxplot._tabaquismo.jpeg
│       ├── tabla_descriptiva.docx     Tabla descriptiva de la muestra
│       └── tabla_modelo.docx          Tabla del modelo final (errores robustos HC3)
└── informe.pdf                        Informe de la actividad
```

## Datos
Archivo: `data/s09_circunf_glucosa.csv` (1000 observaciones, 7 variables).

| Variable | Tipo | Descripción |
|---|---|---|
| sexo | Categórica | Femenino / Masculino |
| edad_a | Numérica | Edad en años (20–80) |
| circunf_cintura_cm | Numérica | Circunferencia de cintura en cm (63.2–169.5) |
| tabaquismo | Categórica | nunca / exfumador / actual |
| glucosa_mg_dL | Numérica | Glucosa en mg/dL (47–342) |
| circunf_brazo_cm | Numérica | Circunferencia de brazo en cm |
| peso_corp_kg | Numérica | Peso corporal en kg |

**Datos faltantes:** `circunf_cintura_cm` tiene 35 valores NA (3.5 %). Las demás variables están completas. El modelo de regresión usa las 965 observaciones completas.

## Cómo reproducir el análisis
1. Descargar o clonar este repositorio.
2. Abrir R (o RStudio) y establecer la carpeta del proyecto como directorio de trabajo.
3. Instalar los paquetes:
   ```r
   install.packages(c("tidyverse", "rio", "gtsummary", "car", "flextable", "here", "quarto"))
   ```
4. Abrir `analisis.qmd` y ejecutarlo.
5. Para generar el HTML:
   ```r
   quarto::quarto_render("analisis.qmd")
   ```

## Uso de IA
El grupo usó Claude (Anthropic) como herramienta de apoyo para entender cómo organizar un repositorio en GitHub y revisar errores del código, por ejemplo rutas de archivos que no funcionaban en otra computadora. Todo lo sugerido fue revisado, probado y corregido por el grupo. El análisis estadístico se ejecutó con los datos asignados y los resultados se verificaron con la salida del propio código. La responsabilidad de las decisiones y de la interpretación es de los integrantes.
