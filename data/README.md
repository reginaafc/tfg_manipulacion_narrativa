# Gestión de Datos del Proyecto

Por motivos de propiedad intelectual y términos de licencia de las competiciones científicas originales, **los conjuntos de datos completos no se redistribuyen en este repositorio**.

## Estructura de carpetas

* `data/raw/`: Archivos originales descargados localmente (ignorados por Git).
* `data/processed/`: Datasets limpios y unificados con el esquema `[id, texto, sensacionalismo, polarizacion, conspiracion]` (ignorados por Git si provienen de fuentes bajo licencia restrictiva).
* `data/sample/`: Pequeña muestra de ejemplo para verificar el funcionamiento de los scripts y notebooks.

## Fuentes utilizadas para entrenamiento y validación

1. **DIPROMATS-ES (IberLEF 2023 / 2024):** Corpus de tuits en español de autoridades y diplomáticos anotados con técnicas de propaganda y narrativas. Solicitado mediante formulario académico a los organizadores (UNED).
2. **Corpus complementarios en español (Hugging Face / IberLEF):** Subconjuntos públicos en español para reforzar clases minoritarias (`DETESTS` / `EXIST` para polarización y `Spanish Fake News Corpus` para sensacionalismo/desinformación).

## Conjunto de prueba (Gold Standard)

* Compuesto por **200–300 titulares y mensajes reales en español** recopilados de medios digitales y redes sociales.
* Anotado de forma independiente por dos evaluadores siguiendo `docs/guia_anotacion_v1.md`, midiendo el acuerdo inter-anotador mediante el coeficiente **$\kappa$ de Cohen** por etiqueta.

