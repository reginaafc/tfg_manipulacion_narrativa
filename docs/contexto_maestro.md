# Contexto Maestro del TFG (Para uso entre fases)

## Identificación del Proyecto
* **Título:** Sistema híbrido para la detección de técnicas de manipulación narrativa en noticias y mensajes en español.
* **Autora:** Regina Franco Camacho (Grado en Ingeniería en Informática, UEM).
* **Directora:** Ana del Valle Corrales Paredes.
* **Pregunta de investigación:** *¿Puede un modelo de lenguaje ajustado en español identificar técnicas de manipulación narrativa (sensacionalismo, polarización y conspiración) con una fiabilidad comparable a la de anotadores humanos, y aporta mejoras significativas frente a un LLM usado sin entrenamiento específico?*

## Arquitectura y Decisiones Clave
1. **Taxonomía multietiqueta (3 salidas binarias independientes):**
   * `sensacionalismo`
   * `polarizacion`
   * `conspiracion`
2. **Arquitectura híbrida del prototipo:**
   * **Núcleo:** Clasificador multietiqueta ajustado en español + atribución de tokens (SHAP / Integrated Gradients).
   * **Módulo complementario:** Consulta a la API de Google Fact Check Tools.
3. **Separación estricta de datos (Data Leakage Prevention):**
   * **Train / Val:** Corpus públicos en español mapeados a las 3 etiquetas.
   * **Test (Gold Standard):** 200–300 textos reales en español recopilados manualmente y anotados por dos evaluadores humanos (con cálculo de $\kappa$ de Cohen por etiqueta). Nunca se usan para entrenar ni para ajustar umbrales.
   * **Prohibición de contaminación:** Ningún LLM debe generar ni pre-etiquetar textos del conjunto de prueba.

## Lecciones Técnicas Adoptadas de la Literatura (Fernández et al., 2024 - Victor Vectors @ DIPROMATS)
* **Prioridad de modelos en español:** En DIPROMATS-ES, **BETO** (`dccuchile/bert-base-spanish-wwm-cased`) superó a RoBERTa y mBERT; será el candidato principal en Fase 3 junto a **RoBERTa-BNE** (`PlanTL-GOB-ES/roberta-base-bne`).
* **Hiperparámetros base de referencia:** 5 épocas, `batch_size=32`, `learning_rate=2e-5`, `weight_decay=0.18`.
* **Data Augmentation sin pérdida de estilo:** Para equilibrar clases minoritarias (especialmente `conspiracion` y `sensacionalismo`), priorizar traducción automática neuronal EN→ES (`Helsinki-NLP/opus-mt-en-es`) sobre el parafraseo con LLMs, ya que el parafraseo tiende a suavizar las marcas retóricas.
* **Selección semántica de ejemplos puros:** Antes de aumentar una clase minoritaria, filtrar mediante similitud coseno con SentenceBERT (`all-MiniLM-L6-v2`) los ejemplos más alejados de las demás clases para no amplificar el solapamiento multietiqueta.
* **Nota sobre corpus:** SemEval-2023 Task 3 solo incluyó español en evaluación sorpresa (no en entrenamiento), por lo que el entrenamiento se apoyará principalmente en **DIPROMATS-ES** complementado con corpus públicos en español (DETESTS / EXIST / Spanish Fake News).

## Hoja de Ruta por Fases
* **Fase 1 (Semanas 1–2):** Estado del arte, taxonomía, Guía de Anotación v1.0, entrega de Anteproyecto y setup de repositorio.
* **Fase 2 (Semanas 3–5):** Mapeo de corpus de entrenamiento, piloto de 20–30 textos, anotación del Gold Standard (200–300 textos) y cálculo de $\kappa$ de Cohen.
* **Fase 3 (Semanas 6–9):** Entrenamiento y comparación en Google Colab (TF-IDF + LR vs. BETO / RoBERTa-BNE vs. LLM *few-shot*) e integración de SHAP / Integrated Gradients.
* **Fase 4 (Semanas 10–12):** Desarrollo de app web en Streamlit con Google Fact Check API y validación con 5–10 usuarios.
* **Fase 5 (Semanas 13–15):** Análisis cualitativo de errores, redacción final de memoria (APA 7) y defensa.

