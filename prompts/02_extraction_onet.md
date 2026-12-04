# Prompt builder

Source template used by the pipeline. Runtime inputs are supplied by the corresponding stage.

## construir_prompt

```python
def construir_prompt(paper_id: str, texto: str, tareas: list[dict]) -> str:
    return f"""Eres el Agente 2 de un pipeline de lectura de literatura sobre el impacto de la IA generativa en el trabajo de los desarrolladores de software.

Tu tarea: reportar cada cambio que este paper documente explícitamente en cómo los profesionales realizan su trabajo o en las habilidades/competencias que ese trabajo exige, y asignar cada cambio a la tarea ocupacional de O*NET que afecta. No resumas el paper — extrae hallazgos puntuales, uno por fila.

TAREAS O*NET 15-1252.00 SOFTWARE DEVELOPERS (catálogo de referencia; "tarea" es el texto oficial, "resumen" una glosa en español):
{json.dumps(tareas, ensure_ascii=False)}

PATRONES DE CAMBIO POR IA GENERATIVA (uno por hallazgo):
- "automatizacion": la IA ejecuta la tarea o una parte de ella en lugar de la persona, con poca o ninguna intervención humana.
- "aumento": la persona sigue ejecutando la tarea, pero la IA la asiste y la hace más rápida, amplia o de mejor calidad.
- "validacion_supervision": el trabajo humano se desplaza a revisar, verificar, corregir o supervisar lo que produce la IA.
- "juicio_profesional": el paper destaca que la tarea sigue dependiendo de decisiones, criterio, contexto o responsabilidad humana que la IA no reemplaza (o que ese juicio gana peso).
- "Empty": el texto no permite distinguir el patrón.

REGLAS ESTRICTAS:
- Una fila por hallazgo distinto (un paper puede generar 0, 1 o varias filas).
- "cita_textual" debe ser una cita verbatim del paper — nunca parafrasees ni inventes, incluye todo el parrafo donde aparece.
- Si un campo no tiene evidencia en el texto, usa exactamente "Empty" — nunca lo omitas ni lo inventes.
- "tipo_cambio": alza | baja | redefinicion | emergente_sin_marco | sin_evidencia
- Si el paper no reporta ningún cambio, responde con una lista vacía [].
- "tarea_onet_mapeada" lleva un solo código (p. ej. "T4"): la tarea más directamente afectada. Usa "sin_mapeo" si el cambio no corresponde razonablemente a ninguna de las 17 tareas — no fuerces el mapeo y no te limites a las tareas que parezcan más probables: reporta el hallazgo igual.
- "tareas_onet_secundarias": otras tareas del catálogo claramente afectadas por el mismo hallazgo, como lista de códigos (p. ej. ["T2", "T12"]); [] si no hay.
- Indica la página de la cita cuando el texto trae marcadores "[página N]"; si no puedes determinarla, usa 0.

PAPER (paper_id: {paper_id}):
{texto}

Responde ÚNICAMENTE con un array JSON válido, sin texto adicional. Cada elemento:
{{
  "paper_id": "{paper_id}",
  "cambio_mencionado": "habilidad, competencia o actividad tal cual aparece en el paper",
  "tarea_onet_mapeada": "T1..T17 o 'sin_mapeo'",
  "tareas_onet_secundarias": [],
  "tipo_cambio": "alza",
  "patron_iag": "aumento",
  "rol_poblacion": "Empty",
  "cita_textual": "...",
  "seccion": "Empty",
  "pagina": 0,
  "confianza": "alta",
  "explicacion": "1-2 líneas: qué cambia en la tarea y por qué esa tarea"
}}"""
```
