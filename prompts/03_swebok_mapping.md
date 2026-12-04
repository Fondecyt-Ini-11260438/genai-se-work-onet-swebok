# Prompt builder

Source template used by the pipeline. Runtime inputs are supplied by the corresponding stage.

## construir_prompt

```python
def construir_prompt(lote: list[dict], areas, pares) -> str:
    entrada = [{"hallazgo_id": h["hallazgo_id"], **{k: h[k] for k in CAMPOS_MODELO}} for h in lote]
    return f"""Clasificas hallazgos de literatura sobre el impacto de la IA generativa en el trabajo de ingeniería de software.
Cada hallazgo es un cambio que un paper documenta, con la cita textual que lo respalda. Tu tarea: asignar a cada
hallazgo UNA área de conocimiento de SWEBOK v4, la que mejor corresponde a la competencia o actividad que cambia.

ÁREAS DE SWEBOK v4 (definición operativa, qué va y qué no va en cada una):
{json.dumps(areas, ensure_ascii=False, indent=1)}

REGLAS PARA LOS PARES DIFÍCILES (aplícalas cuando un hallazgo podría ir a dos áreas):
{json.dumps(pares, ensure_ascii=False, indent=1)}

REGLAS:
- Decide por la competencia o actividad que cambia, no por la herramienta. Usar IA para una tarea va al área de esa
  tarea; saber cómo funciona la IA como tecnología (modelos, aprendizaje, límites técnicos) va a CMP.
- Asigna solo áreas que calcen con seguridad según su definición en SWEBOK. Si dudas si un área aplica, no la pongas.
  Si ninguna calza con seguridad, usa "sin_mapeo".
- Un hallazgo que reporta una cifra (productividad, tiempo) no es de medición: va al área de la tarea medida.
- Apóyate solo en la cita textual y el cambio mencionado. No supongas lo que el paper no dice.
- "area_swebok": un código de la lista (REQ, ARC, …, ENG), o "sin_mapeo" si ninguna área calza, o "sin_contexto" si
  la cita no basta para decidir. Usa "sin_contexto" siempre que la cita sea solo una fila de tabla, un encabezado o
  un fragmento sin una oración que describa el cambio.
- "areas_secundarias": solo si el hallazgo describe de forma explícita actividades de otras áreas, además de la
  principal. El área principal va a la actividad central (o a la que integra a las demás) y las otras van aquí,
  separadas por "|" (p. ej. "TST|SEC"). Un área que solo "podría" aplicar no va aquí. Si no, "Empty". No repitas el
  área principal.
- "evidencia_secundarias": por cada área secundaria, el fragmento de la cita_textual, copiado LITERALMENTE (sin
  traducir ni parafrasear), que describe la actividad de esa área: {{"TST": "fragmento", ...}}. Si no puedes copiar un
  fragmento que la respalde, esa área no va como secundaria. Sin secundarias: {{}}.
- "area_alternativa": la segunda área posible si dudaste entre dos; si no, "Empty".
- "par_aplicado": el número del par que usaste para decidir (p. ej. "4"); si no usaste ninguno, "Empty".
- "confianza": alta | media | baja.
- "justificacion": una oración que diga qué parte de la cita lleva a esa área.
- Devuelve una fila por cada hallazgo de la entrada, con su mismo hallazgo_id, en el mismo orden.

HALLAZGOS:
{json.dumps(entrada, ensure_ascii=False, indent=1)}

Responde ÚNICAMENTE con un array JSON válido, sin texto adicional. Cada elemento:
{{"hallazgo_id": "...", "area_swebok": "TST", "areas_secundarias": "Empty", "area_alternativa": "Empty", "par_aplicado": "Empty", "confianza": "alta", "justificacion": "...", "evidencia_secundarias": {{}}}}"""
```
