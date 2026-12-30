# Respuesta emocional a la música electrónica (EDM)

**Proyecto final de Data Analytics — IT Academy · Barcelona Activa**  
Autora: Sònia Shah Llois

## Descripción

¿Se producen cambios inmediatos en el estrés, el estado emocional y la energía después de escuchar música electrónica de alta intensidad? Este proyecto analiza las puntuaciones de un cuestionario antes y después de escuchar una playlist común de EDM, y explora si la respuesta varía en función de la preferencia musical, el sexo y el contexto familiar.

Se emplea un diseño PRE–POST intraindividual (las dos puntuaciones corresponden al mismo registro), sin grupo de control. La muestra completa incluye 50 registros. El subconjunto de protocolo completo (35 registros) incluye a quienes escucharon toda la playlist sin interrupciones y se utiliza para evaluar la sensibilidad de los resultados.

## Objetivos

- Cuantificar los cambios individuales en estrés, estado emocional y energía.
- Analizar si los cambios difieren según el sexo, tener hijos, la etapa familiar y la convivencia con hijos el día del estudio.
- Explorar la asociación entre la preferencia por la EDM y los cambios observados.
- Evaluar si los resultados se mantienen al restringir el análisis al protocolo completo.

## Flujo de trabajo

| Paso | Herramienta | Trabajo realizado |
| --- | --- | --- |
| Recogida | Google Forms · CSV | Cuestionario PRE–POST, difusión y exportación de las respuestas. |
| 01. Exploración inicial | Power BI | Recuentos, porcentajes y visualizaciones exploratorias del perfil, la escucha y las puntuaciones. |
| 02. EDA y ETL | Python · pandas | Inspección, calidad de datos, normalización, validaciones y variables derivadas: deltas, etapa familiar y protocolo. Exportación del CSV depurado. |
| 03. Análisis estadístico | Python · SciPy · Matplotlib | Análisis descriptivo mediante medias de puntuaciones y deltas, medianas y RIC complementarios; contrastes inferenciales, corrección de Holm, tamaños del efecto, gráficos y sensibilidad. |
| 04. Comunicación | PDF · PowerPoint | Informe científico y presentación de defensa. |

## Principales resultados

Muestra completa (N = 50). Δ = puntuación POST − puntuación PRE. Las puntuaciones originales están en una escala 0–10.

| Dimensión | Media PRE | Media POST | Δ medio | Mediana de Δ | p Holm (Wilcoxon) | r biserial de rangos |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Estrés | 6,24 | 5,04 | −1,20 | −1 | 0,0004 | −0,667 |
| Estado emocional | 6,44 | 7,20 | +0,76 | 0 | 0,0031 | +0,611 |
| Energía | 6,06 | 7,34 | +1,28 | +1 | <0,0001 | +0,785 |

Se observan cambios significativos en las tres dimensiones tras la corrección de Holm, con tamaños del efecto grandes según los umbrales orientativos empleados. El patrón global se mantiene en el protocolo completo.

El análisis familiar revela patrones exploratorios: entre los cuatro grupos con sexo declarado, las madres presentan los mayores cambios medios. La convivencia con hijos ese día se asocia a una mayor reducción del estrés en la muestra completa, pero pierde significación al restringir la muestra al protocolo completo. No se detectan diferencias significativas por sexo o etapas familiares tras el ajuste de Holm, ni asociaciones significativas con la preferencia musical. La información inferencial detallada se encuentra en el notebook 03.

## Métodos de análisis

- **Descriptiva:** frecuencias, porcentajes, medias PRE y POST, media del delta individual, medianas y rango intercuartílico.
- **Diagnóstico:** Shapiro–Wilk y gráficos Q–Q de las diferencias.
- **Inferencia:** Wilcoxon emparejado, Mann–Whitney U, Kruskal–Wallis y correlaciones de Spearman, según la pregunta analizada.
- **Comparaciones múltiples:** corrección de Holm por familia de contrastes, α = 0,05.
- **Magnitudes:** r biserial de rangos, épsilon cuadrado y rho de Spearman, según el contraste.
- **Sensibilidad:** repetición de los análisis sobre el subconjunto de protocolo completo; no se trata de dos muestras independientes.

## Estructura del repositorio

```text
Proyecto_EDM/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   │   └── EDM_BDoriginal.csv
│   └── processed/
│       └── EDM_datos_limpios.csv
├── 01_PowerBI/
│   ├── 01_EDM_exploracion.pbix
│   └── 01_EDM_exploracion.pdf
├── 02_03_notebooks/
│   ├── 02_EDM_EDA_ETL.ipynb
│   └── 03_EDM_Analisis_Estadistico.ipynb
└── 04_Documentacion/
    └── README.md
```

La carpeta de documentación queda reservada para `EDM_Informe_Final.pdf` y `EDM_Presentacion_Final.pptx`.

## Cómo reproducir el análisis

1. Descargar o clonar el repositorio y conservar su estructura.
2. Instalar Python (se recomienda 3.11 o 3.12) y las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Abrir la carpeta raíz del proyecto en JupyterLab o Visual Studio Code.
4. Ejecutar todas las celdas de [02_EDM_EDA_ETL.ipynb](02_03_notebooks/02_EDM_EDA_ETL.ipynb) en orden. Lee `data/raw/EDM_BDoriginal.csv` y genera `data/processed/EDM_datos_limpios.csv`.
5. Ejecutar todas las celdas de [03_EDM_Analisis_Estadistico.ipynb](02_03_notebooks/03_EDM_Analisis_Estadistico.ipynb). Utiliza el fichero depurado para generar todas las tablas y gráficos.
6. Consultar el [PDF de la exploración](01_PowerBI/01_EDM_exploracion.pdf). Para abrir y actualizar el PBIX se necesita Power BI Desktop. Si se mueve el proyecto o cambia de ordenador, modificar la ruta del CSV en Power Query si Power BI no encuentra el origen.

Los notebooks utilizan rutas relativas detectando la raíz del proyecto; pueden ejecutarse desde la raíz o desde la carpeta de notebooks. No es necesario modificar el código al cambiar de ordenador si se conserva la estructura.

## Limitaciones y posibles aplicaciones

La muestra es pequeña, voluntaria y no representativa; el diseño carece de grupo de control y las medidas son autorreportadas. No se puede atribuir causalidad a la música ni extrapolar los resultados a todos los oyentes. Los subgrupos familiares son reducidos y están sujetos a sesgo de selección por cumplimiento.

El análisis puede orientar futuras investigaciones y pruebas de experiencias de escucha, segmentación de audiencias y diseño de playlists orientadas al bienestar percibido. Estas aplicaciones deben validarse con estudios controlados y muestras mayores.

## Autoría y derechos de uso

© 2026 Sònia Shah Llois. Todos los derechos reservados.

Este proyecto ha sido desarrollado como trabajo final de la formación de Data Analytics de IT Academy – Barcelona Activa.

Su publicación tiene una finalidad académica, divulgativa y de consulta. No se autoriza la reproducción, modificación, redistribución, explotación comercial ni utilización total o parcial del trabajo, incluyendo el código, los conjuntos de datos, los análisis, las visualizaciones y la documentación, sin la autorización expresa de la autora.

No está permitido presentar este trabajo, sus resultados o sus conjuntos de datos como propios, ni reutilizarlos para la elaboración de otros proyectos académicos o profesionales sin autorización expresa.
Cualquier referencia al proyecto deberá reconocer debidamente su autoría.
