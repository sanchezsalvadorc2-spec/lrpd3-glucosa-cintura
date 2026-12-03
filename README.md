# Relación entre circunferencia de cintura y glucosa

Curso: Sistematización y Métodos Estadísticos
Actividad: LRPD 3

## Descripción
Análisis reproducible en R de la asociación entre la circunferencia de cintura (cm) y la glucosa en sangre (mg/dL). Incluye:

- Exploración descriptiva de los datos
- Regresión lineal simple (glucosa ~ circunferencia de cintura)
- Prueba t de glucosa por sexo
- ANOVA de glucosa por tabaquismo

## Integrantes
- Ariana (@aricastr1406-cloud): datos y exploración
- Valentina (@manriquevalentina02-alt): modelo y pruebas
- Yamile (@sanchezsalvadorc2-spec): repositorio
- Renzo (@renzorojas0701-boop): informe

## Estructura del repositorio
```
├── README.md                  Descripción del proyecto y cómo reproducirlo
├── analisis.R                 Documento reproducible (código y comentarios)
├── analisis.html              Versión compilada del análisis
├── data/
│   └── s09_circunf_glucosa.csv
├── resultados/
│   ├── tabla_modelo.docx      Tabla del modelo final
│   └── figuras/               Gráficos guardados
└── informe.pdf                Informe de la actividad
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
   install.packages(c("tidyverse", "here", "rio", "gtsummary", "car"))
   ```
4. Ejecutar `analisis.R`.
5. Para generar el HTML:
   ```r
   rmarkdown::render("analisis.R")
   ```

## Uso de IA
[Completar con honestidad: por ejemplo, "Se usó Claude (Anthropic) como apoyo para entender la organización del repositorio y redactar borradores del README e informe. El grupo revisó y verificó el contenido."]
