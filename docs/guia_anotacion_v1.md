# Guía de Anotación v1.0 — Detección de Técnicas de Manipulación Narrativa en Español

## 1. Objetivo y reglas generales

Esta guía establece los criterios operativos para etiquetar textos breves en español (titulares con entradilla o publicaciones de redes sociales) en tres categorías de manipulación narrativa: **`SENSACIONALISMO`**, **`POLARIZACIÓN`** y **`CONSPIRACIÓN`**.

* **Naturaleza multietiqueta:** Un mismo texto puede recibir **0, 1, 2 o las 3 etiquetas** de forma simultánea. Cada categoría debe evaluarse de manera independiente.
* **Criterio de evidencia textual:** Etiqueta únicamente en función de los rasgos discursivos presentes en el texto analizado, evitando suposiciones externas sobre la línea editorial del medio o la ideología del autor.
* **Regla de citas entrecomilladas:** La reproducción literal y entrecomillada de declaraciones duras de un protagonista o víctima **no** convierte un texto en manipulador si el narrador/periodista mantiene un encuadre descriptivo y neutro.
* **Criterio ante la duda:** Si asignar una etiqueta requiere una inferencia subjetiva excesiva sin marcas lingüísticas claras, **no** se marca dicha etiqueta.

---

## 2. Definiciones operativas y ejemplos

### 2.1. `SENSACIONALISMO`
* **Definición:** Uso de lenguaje emocionalmente cargado, hipérboles, alarmismo injustificado o recursos de *clickbait* destinados a provocar impacto, indignación, miedo o morbo por encima de la información factual.
* **Marcadores habituales:** Adjetivos extremos (*brutal, apocalíptico, escandaloso, demoledor*), exclamaciones dramáticas, metáforas belicistas (*destroza, humilla, estalla*), ocultación deliberada del dato clave (*"Lo que nadie te cuenta..."*, *"No creerás lo que pasó..."*).
* **Criterio de exclusión (Qué NO es):** Informar con sobriedad sobre un hecho objetivamente grave (una catástrofe, un crimen o una crisis económica) usando un tono descriptivo.

**Ejemplos:**
* **[+] Positivo:** *"¡ESCÁNDALO MAYÚSCULO! La medida que arruinará tu bolsillo mañana mismo y que los medios intentan ocultar."*
* **[+] Positivo:** *"El brutal zasca que deja completamente humillado al ministro en pleno directo."*
* **[-] Negativo:** *"El temporal deja tres fallecidos y más de dos mil evacuados en el sur del país."*
* **[!] Caso frontera (NO marcar):** *"Preocupación en el sector agrícola tras caer las exportaciones un 18% en el último trimestre."*

---

### 2.2. `POLARIZACIÓN`
* **Definición:** Construcción de un marco antagónico de **"nosotros frente a ellos"** que deshumaniza, ridiculiza, etiqueta peyorativamente o culpa en bloque a un grupo social, político, ideológico o institucional, anulando matices.
* **Marcadores habituales:** Etiquetas despectivas o generalizaciones (*los de siempre, la casta, parásitos, radicales, borregos, vendepatrias*), falacia de falso dilema (*"o estás con el pueblo o con los traidores"*), *whataboutism* usado para deslegitimar al rival.
* **Criterio de exclusión (Qué NO es):** La crítica política o social dura, la exposición de datos que perjudican a un partido/colectivo o el reporte de un conflicto diplomático o electoral sin insultos ni generalizaciones deshumanizantes.

**Ejemplos:**
* **[+] Positivo:** *"Los de siempre vuelven a saquear el país mientras aplauden sus palmeros subvencionados."*
* **[+] Positivo:** *"O defiendes nuestras fronteras hoy, o eres cómplice de quienes quieren destruir nuestra identidad."*
* **[-] Negativo:** *"La oposición critica la reforma fiscal y advierte de que reducirá la inversión empresarial en un 4%."*
* **[!] Caso frontera (MARCAR):** *"Mientras los trabajadores madrugan para pagar impuestos, esa élite de parásitos vive a cuerpo de rey."*

---

### 2.3. `CONSPIRACIÓN`
* **Definición:** Atribución de eventos, crisis o decisiones públicas a un **plan secreto, deliberado y coordinado** por una élite, organización oculta o grupo poderoso con fines maliciosos, sin respaldo verificable y presentando la falta de pruebas como evidencia de encubrimiento.
* **Marcadores habituales:** Referencias a agendas ocultas (*plan maestro, experimento social, control poblacional, ingeniería social*), menciones a élites en la sombra (*los que mueven los hilos*), invulnerabilidad a la refutación (*"lo llaman casualidad, pero está todo diseñado"*).
* **Criterio de exclusión (Qué NO es):** Informar sobre casos reales o presuntos de corrupción, espionaje o conflictos geopolíticos investigados por instituciones o analistas con hechos concretos.

**Ejemplos:**
* **[+] Positivo:** *"No es una crisis energética: es un plan diseñado desde hace años para empobrecernos y controlar cuándo podemos salir de casa."*
* **[+] Positivo:** *"Silencian a los médicos que descubrieron la cura porque a las farmacéuticas no les interesa acabar con el negocio."*
* **[-] Negativo:** *"La Fiscalía investiga una presunta trama de comisiones ilegales en la adjudicación de contratos públicos entre 2021 y 2023."*
* **[!] Caso frontera (NO marcar):** *"El gobierno ocultó durante semanas el informe técnico sobre el estado de la presa."*

---

## 3. Protocolo de calibración (Piloto y Gold Standard)

1. **Prueba piloto (20–30 textos):** Dos anotadores etiquetan de forma ciega e independiente la misma muestra.
2. **Medición de acuerdo:** Se calcula el coeficiente $\kappa$ de Cohen de manera independiente para cada una de las tres etiquetas binarias.
3. **Resolución y refinamiento:** Se revisan únicamente los desacuerdos, se incorporan nuevas reglas de desempate en la **v2.0** de esta guía y se procede a anotar el conjunto de prueba definitivo (**200–300 textos**).

