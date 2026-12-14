# Sistema híbrido para la detección de técnicas de manipulación narrativa en noticias y mensajes en español

Trabajo de Fin de Grado (TFG) — Grado en Ingeniería en Informática  
**Autora:** Regina Franco Camacho  
**Directora:** Ana del Valle Corrales Paredes  
**Universidad Europea de Madrid (Curso 2026–2027)**

---

## Descripción del proyecto

Este repositorio contiene el código, la documentación metodológica y el prototipo funcional de un **sistema híbrido de análisis informativo en español** que combina:
1. **Clasificación multietiqueta de manipulación narrativa (PLN):** Identificación automática de tres macro-categorías retóricas (**Sensacionalismo**, **Polarización** y **Conspiración**) mediante modelos Transformer ajustados en español (**BETO** y **RoBERTa-BNE**).
2. **Explicabilidad a nivel de token:** Atribución de importancia mediante SHAP / Integrated Gradients para resaltar los fragmentos textuales que motivan cada predicción.
3. **Verificación factual complementaria:** Consulta en tiempo real a la **API de Google Fact Check Tools** para recuperar desmentidos previos publicados por agencias acreditadas.

## Pregunta de investigación

> *¿Puede un modelo de lenguaje ajustado en español identificar técnicas de manipulación narrativa (sensacionalismo, polarización y conspiración) con una fiabilidad comparable a la de anotadores humanos, y aporta mejoras significativas frente a un modelo de lenguaje de gran tamaño (LLM) utilizado sin entrenamiento específico?*

## Estructura del repositorio

```text
tfg-manipulacion-narrativa/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   ├── guia_anotacion_v1.md
│   └── contexto_maestro.md
├── data/
│   ├── README.md
│   ├── sample/
│   └── processed/
├── notebooks/
│   ├── 01_mapeo_y_EDA.ipynb
│   ├── 02_baseline_tfidf.ipynb
│   ├── 03_finetuning_beto_roberta.ipynb
│   ├── 04_evaluacion_llm_fewshot.ipynb
│   └── 05_explicabilidad_shap.ipynb
├── src/
│   ├── metrics.py
│   ├── explainability.py
│   └── factcheck_api.py
└── app/
    └── app.py
