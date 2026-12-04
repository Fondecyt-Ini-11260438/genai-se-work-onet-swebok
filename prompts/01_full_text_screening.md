# Prompt builder

Source template used by the pipeline. Runtime inputs are supplied by the corresponding stage.

## construir_prompt

```python
def construir_prompt(pid: str, paginas: list[dict], meta: dict, taxonomia: str,
                     parte: tuple[int, int] | None = None) -> str:
    """Prompt de evaluación. `paginas` es el texto a evaluar; `parte` = (n, total) cuando el documento se
    divide porque no cabe entero en una llamada."""
    titulo = meta.get("title", "Empty") if meta else "Empty"
    anio = meta.get("year", "Empty") if meta else "Empty"
    venue = meta.get("venue", "Empty") if meta else "Empty"
    cluster_asignado = meta.get("cluster", "desconocido") if meta else "desconocido"
    nota_parte = ""
    if parte:
        nota_parte = (f"\nNOTA: este documento es largo y se evalúa por partes. A continuación va la PARTE {parte[0]} de "
                      f"{parte[1]} (páginas {paginas[0]['pagina']}–{paginas[-1]['pagina']}). Evalúa solo lo que esta "
                      f"parte permite afirmar; en los criterios sin evidencia en esta parte responde \"Empty\". Otra "
                      f"llamada consolidará las partes.\n")

    return f"""Eres un asistente experto en metodología de Revisiones Sistemáticas de la Literatura (SLR) en Ingeniería de Software. Tu tarea es evaluar el artículo científico provisto a continuación y clasificarlo estrictamente según los criterios de inclusión y exclusión dados.

### METADATOS DEL ARTÍCULO

- ID: {pid}
- Título: {titulo}
- Año: {anio}
- Venue: {venue}

### CLUSTER ASIGNADO POR EL PIPELINE DE BÚSQUEDA (señal, no verdad absoluta — verifica contra el texto y la taxonomía)

Cluster: {cluster_asignado}

TAXONOMÍA REAL DE CLUSTERS HODDC (roles válidos por cluster — para aplicar IC1 no asumas qué roles pertenecen a cada cluster, verifícalo contra esta lista):
{taxonomia}

### TEXTO A EVALUAR

{nota_parte}
<<<DOCUMENTO>>>
{texto_de_paginas(paginas)}
<<<FIN_DOCUMENTO>>>

### CRITERIOS FIJOS DEL PROTOCOLO

Evalúa el texto exclusivamente contra estos criterios, sin modificarlos ni inferir reglas externas:

Criterios de Inclusión (debe cumplir todos para calificar como INCLUDE):
{CRITERIOS_INCLUSION}

Criterios de Exclusión (cualquiera de estos descarta el paper inmediatamente):
{CRITERIOS_EXCLUSION}

### REGLAS OPERATIVAS Y DE CONTROL DE ALUCINACIONES

1. Analiza únicamente el texto contenido dentro de <<<DOCUMENTO>>> y los METADATOS provistos. No recurras a memoria externa.
2. Cada justificación debe acompañarse obligatoriamente de una cita textual verbatim del documento. Si el dato no figura explícitamente en el texto, escribe exactamente "Empty".
3. Regla de decisión:
   - Si se detecta cualquier criterio de exclusión (EC1–EC4): decision = "EXCLUDE".
   - Si cumple todos los IC aplicables y ningún EC: decision = "INCLUDE".
   - Si el texto está incompleto, faltan datos o la evidencia no es concluyente: decision = "UNCERTAIN".
4. Confianza (confianza): asígnala entre 0.0 y 1.0. Si la decisión es "UNCERTAIN", debe ser inferior a 0.7.
5. Indica la página de la cita usando los marcadores "[página N]" del documento; si no puedes determinarla, usa "Empty".

### FORMATO DE SALIDA REQUERIDO

Responde ÚNICAMENTE un objeto JSON válido con la siguiente estructura, sin texto explicativo, markdown de bloques de código ni introducciones:

{{
  "paper_id": "{pid}",
  "decision": "INCLUDE | EXCLUDE | UNCERTAIN",
  "criterio_primario_gatillado": "código del criterio decisivo (ej. EC1, EC2, IC2) o 'NINGUNO'",
  "confianza": 0.0,
  "justificacion_resumida": "Explicación concreta de 1 a 2 líneas del motivo de la decisión",
  "cita_textual_justificacion": "Cita textual verbatim del documento o 'Empty'",
  "ubicacion_cita": {{
    "seccion": "nombre de la sección o 'Empty'",
    "pagina": "número de página o 'Empty'"
  }},
  "evaluacion_criterios": {{
    "IC1_cluster_hoddc": {{"cumple": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "IC2_impacto_genai_skills_roles": {{"cumple": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "IC3_anio_2022_2026": {{"cumple": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "IC4_peer_reviewed": {{"cumple": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "EC1_genai_como_herramienta": {{"aplica": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "EC2_sin_poblacion_it": {{"aplica": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "EC3_sin_datos_empiricos": {{"aplica": true/false/"Empty", "evidencia": "cita o 'Empty'"}},
    "EC4_duplicado": {{"aplica": true/false/"Empty", "evidencia": "cita o 'Empty'"}}
  }}
}}"""
```

## construir_prompt_consolidacion

```python
def construir_prompt_consolidacion(pid: str, meta: dict, parciales: list[dict]) -> str:
    """Prompt que une las evaluaciones de las partes de un documento largo en una decisión única."""
    titulo = meta.get("title", "Empty") if meta else "Empty"
    return f"""Eres un asistente experto en metodología de Revisiones Sistemáticas de la Literatura (SLR) en Ingeniería de Software. El artículo "{titulo}" (ID {pid}) es largo y se evaluó por partes de páginas consecutivas. Abajo están las evaluaciones parciales de cada parte, hechas con los mismos criterios. Consolídalas en UNA decisión final para el documento completo.

### CRITERIOS FIJOS DEL PROTOCOLO

Criterios de Inclusión (debe cumplir todos para calificar como INCLUDE):
{CRITERIOS_INCLUSION}

Criterios de Exclusión (cualquiera de estos descarta el paper inmediatamente):
{CRITERIOS_EXCLUSION}

### EVALUACIONES PARCIALES

{json.dumps(parciales, ensure_ascii=False, indent=1)}

### REGLAS DE CONSOLIDACIÓN

1. Un criterio de inclusión cumple si alguna parte aporta evidencia de que cumple; un criterio de exclusión aplica si alguna parte aporta evidencia de que aplica. Si ninguna parte da evidencia, "Empty".
2. Usa solo la evidencia y las citas ya presentes en las evaluaciones parciales (son verbatim y con página); no inventes citas ni recurras a memoria externa.
3. Regla de decisión: cualquier EC aplicable → "EXCLUDE"; todos los IC aplicables y ningún EC → "INCLUDE"; evidencia incompleta o no concluyente → "UNCERTAIN" (confianza inferior a 0.7).
4. Responde ÚNICAMENTE un objeto JSON válido con exactamente la misma estructura que cada evaluación parcial (paper_id, decision, criterio_primario_gatillado, confianza, justificacion_resumida, cita_textual_justificacion, ubicacion_cita, evaluacion_criterios)."""
```

## Criteria supplied at runtime

```python
CRITERIOS_INCLUSION = """
IC1: El paper estudia a profesionales del cluster HODDC como sujeto principal
IC2: Documenta el impacto de GenAI/LLMs en habilidades, roles o tareas profesionales
IC3: Año de publicación entre 2022 y 2026
IC4: Publicación peer-reviewed (conferencia o journal)
""".strip()

CRITERIOS_EXCLUSION = """
EC1: Usa GenAI meramente como herramienta de apoyo a la investigación y no como objeto de estudio
EC2: Sin población IT/tecnológica definida (enfocado en medicina, educación general, manufactura, etc.)
EC3: Artículo de opinión, perspectiva o ensayo sin datos empíricos
EC4: Duplicado o versión preliminar redundante de un paper ya registrado
""".strip()

```
