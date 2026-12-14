# Proyecto Final – TecniBot – Agente RAG de soporte técnico
Autor: Alan Leiva · Fecha: diciembre 2026

Resumen: TecniBot responde por **Telegram** las consultas técnicas sobre los equipos e insumos dentales que distribuye **Biotech**, usando solo sus manuales y fichas técnicas. Un agente decide en cada consulta si **responde**, **deriva a un ejecutivo** o activa un **protocolo de seguridad**. Los manuales se cargan solos desde **Google Drive**, y todo queda registrado en **Google Sheets** con avisos por **Gmail**.

---

## Contenido de la carpeta

<!-- GUÍA: tabla simple con cada archivo y qué es. Debe calzar con lo que subas a Drive. -->

| Archivo | Descripción |
| --- | --- |
| `workflow-agente-rag.json` | |
| `workflow-errores.json` | |
| `README.md` | |
| `/capturas` | |

---

## 1. Caso de negocio

### 1.1 Proceso manual actual
<!-- GUÍA: describe paso a paso qué hace hoy una persona cuando recibe una consulta técnica.
Preguntas para ayudarte:
- ¿Quién pregunta? (vendedores, técnicos, clínicas)
- ¿Qué tiene que hacer el ejecutivo para responder? (buscar el manual, leer en inglés, traducir…)
- ¿Qué problemas tiene ese proceso? (tiempo, disponibilidad, errores, sin registro) -->

### 1.2 Costo actual (estimado)
<!-- GUÍA: tabla con tus supuestos. Datos que ya usaste:
- Costo hora hombre: USD 8 (tu dato de la Entrega 1)
- Consultas por semana: 40 (estimado) → ≈173 al mes
- Minutos por consulta: 12 (estimado)
- Horas al mes = 173 × 12 / 60 = 34,6 h → costo ≈ USD 277/mes
Aclara cuáles datos son reales y cuáles estimados. -->

| Supuesto | Valor |
| --- | --- |
| | |

### 1.3 ROI estimado
<!-- GUÍA: tabla ahorro vs. costos. Cálculos de referencia:
- Tasa de resolución del bot: 70 % (estimado) → ahorro ≈ USD 194/mes
- API Claude Haiku: ≈ USD 0,20/mes (medido: ~8.400 tokens por consulta)
- Servidor VPS (producción): ≈ USD 25/mes (estimado)
- Mantención 2 h/mes × USD 8 = USD 16/mes
- Ahorro neto ≈ USD 153/mes
- Implementación: 30 h × USD 8 = USD 240
- Recuperación: 240 / 153 ≈ 1,6 meses · ROI primer año ≈ 660 %
Fórmula ROI = (ahorro neto anual − inversión) / inversión × 100 -->

### 1.4 Por qué conviene automatizarlo y cuándo deja de convenir
<!-- GUÍA: 2 párrafos o viñetas.
- Por qué escala: costo manual crece por cada consulta; costo del bot casi cero por consulta.
- Límites del ROI: ¿con cuántas consultas deja de convenir? (≈13/semana con estos números),
  ¿qué pasa si la mayoría de preguntas son de precio/stock?, ¿y si los manuales son escaneados? -->

### 1.5 Por qué es un buen candidato para RAG
<!-- GUÍA: 3-4 líneas. La información existe pero está en manuales largos, en inglés, que cambian.
No cabe en un prompt; una FAQ fija quedaría desactualizada. -->

---

## 2. Arquitectura del workflow

<!-- GUÍA: pon la captura del canvas y explica el flujo en 3 bloques.
Tip: la consigna pide que cada nodo "esté por una razón": explica el PARA QUÉ de cada uno, no solo el qué. -->

![Canvas del workflow](capturas/01-canvas-workflow.png)

### 2.1 Entrada 1: carga automática de manuales (Google Drive)
<!-- GUÍA: lista los nodos en orden con su propósito:
Drive Trigger → ¿Es PDF? → Neon: borrar versión anterior → Drive: descargar → Neon: insertar (Data Loader + Text Splitter 1000/200 + Embeddings bge-m3) → Sheets: registro.
Incluye los documentos que cargaste: manual (67 fragmentos), folleto (7), ficha técnica (11). -->

### 2.2 Entrada 2: consultas por Telegram (RAG + AI Agent)
<!-- GUÍA: Telegram Trigger → ¿Es texto? → aviso "recibí tu consulta" → Buscar en fichas (8 fragmentos) → Aggregate → ¿Hay contexto? → AI Agent (Claude Haiku + memoria Postgres + Structured Output Parser) → Switch. -->

### 2.3 Decisión del agente y salidas
<!-- GUÍA: tabla con las 3 acciones (responder / derivar / seguridad) + qué hace el flujo en cada caso
(Telegram, Sheets Consultas/Tickets, Gmail) + qué pasa si el agente falla. -->

| Acción | Qué hace el flujo |
| --- | --- |
| responder | |
| derivar | |
| seguridad | |
| error / acción inválida | |

### 2.4 Por qué un AI Agent con RAG y no un nodo de IA simple
<!-- GUÍA: punto clave de la evaluación. Argumentos:
1. Toma una decisión que cambia el camino del flujo (no solo genera texto).
2. Tiene memoria por usuario (preguntas de seguimiento).
3. Aplica políticas del system prompt y devuelve JSON validable.
4. RAG porque los manuales son largos y cambian; una consulta estática no alcanza. -->

---

## 3. Elección del modelo: local vs. nube

### 3.1 Decisión
<!-- GUÍA: tabla por paso de IA (agente / embeddings): modelo, dónde corre, por qué.
Tu decisión: agente en la nube (Claude Haiku 5.5) + embeddings locales (bge-m3 en Ollama) = híbrido. -->

### 3.2 Justificación con los 3 criterios
<!-- GUÍA: un párrafo o viñeta por criterio:
- Costo según volumen (~173 consultas/mes → ≈USD 0,20/mes de API)
- Privacidad (manuales se vectorizan en local; solo pregunta + fragmentos van a la nube)
- Independencia (se depende de Anthropic; mitigación: el modelo es un sub-nodo intercambiable) -->

### 3.3 Evidencia de tus pruebas
<!-- GUÍA: tu argumento más fuerte. Compara con la Entrega 4:
- Local (qwen2.5:3b, solo CPU): 4 a 7 minutos por respuesta, confundía etiquetas de tablas, fallaba el tool calling (qwen 7B).
- Híbrido (Claude Haiku): 7,5 a 15 segundos por consulta; el agente solo ~2,5 s. ≈40 veces más rápido.
- nomic-embed-text no encontraba datos en manuales en inglés → por eso bge-m3. -->

### 3.4 Base vectorial
<!-- GUÍA: Neon (PostgreSQL + pgvector), plan gratuito. Estrategia: fragmentos 1000/200, top 8, metadatos file_id y archivo.
La memoria del agente también va en Neon (tabla tecnibot_memoria). -->

### 3.5 ¿Sirve en un escenario realista?
<!-- GUÍA: separa prototipo vs. producción.
- Prototipo: PC personal + túnel temporal → no sirve para clientes reales (si se apaga el PC, cae el bot).
- Producción: VPS sin GPU (n8n + Ollama bge-m3) 24/7 con dominio fijo + Claude por API.
- Alternativa evaluada: todo en la nube (por qué se descartó o cuándo convendría). -->

---

## 4. Manejo de errores y casos límite

<!-- GUÍA: la consigna pide al menos 2; tú tienes 7, y 3 PROBADOS EN VIVO (eso suma mucho).
Para cada uno: qué puede fallar → cómo lo maneja el flujo → (si aplica) cómo lo probaste.
1. Vector Store caído / sin resultados → Always Output Data + On Error Continue + If ¿Hay contexto? → deriva sin llamar a Claude. PROBADO (Ollama apagado).
2. Falla del LLM (timeout, saldo, JSON mal formado) → reintentos + salida de error → mensaje de respaldo + Sheets Errores.
3. Acción inválida del agente → fallback del Switch.
4. Entrada inválida → ¿Es texto? / ¿Es PDF?
5. Agente interpretando mal → reglas del prompt (no inventar, fuentes contradictorias). PROBADO (100 vs 150 esterilizaciones).
6. Falla no prevista → workflow de errores (Error Trigger → Gmail).
7. Documento procesado dos veces → borrado previo por file_id o nombre. PROBADO (201 → 67). -->

| # | Punto de falla | Cómo lo maneja | ¿Probado? |
| --- | --- | --- | --- |
| 1 | | | |
| 2 | | | |

---

## 5. System prompt del agente

<!-- GUÍA: pega el system prompt COMPLETO desde el nodo TecniBot (AI Agent) → Options → System Message.
Cópialo desde n8n (no desde un archivo viejo) para que sea exactamente el que usaste.
Agrega también el mensaje de usuario (CONTEXTO + PREGUNTA) y el formato JSON de salida. -->

```text
[pega aquí el system prompt]
```

**Formato de salida (Structured Output Parser):**

```json
{
  "accion": "responder | derivar | seguridad",
  "respuesta": "Texto para el cliente",
  "motivo": "Por qué se eligió esta acción"
}
```

---

## 6. Pruebas realizadas

<!-- GUÍA: tabla con cada prueba: qué enviaste, qué respondió, tiempo (de la pestaña Executions) y nombre de la captura.
Tus pruebas: 1) carga desde Drive, 2) requisitos del PC, 3) esterilizaciones (contradicción), 4) precio (derivar),
5) humo (seguridad), 6) /start, 7) antiduplicado, 8) Ollama apagado.
Agrega un párrafo "Hallazgos": qué problema encontraste (duplicados) y cómo lo resolviste. Los evaluadores valoran eso. -->

| # | Prueba | Resultado | Tiempo | Captura |
| --- | --- | --- | --- | --- |
| 1 | | | | |

---

## 7. Cómo ponerlo en marcha

<!-- GUÍA: pasos cortos para que otra persona pueda reproducirlo:
importar los .json, credenciales necesarias, extensión vector en Neon, ollama pull bge-m3,
carpeta de Drive y hoja de Sheets, correo del ejecutivo, Error Workflow, Publish + URL pública. -->

1.
2.
3.

---

## 8. Conclusiones (opcional)

<!-- GUÍA: 3-5 líneas con lo que aprendiste. Ideas:
- Qué cambió desde la Entrega 1 hasta acá.
- La decisión local vs. nube se tomó con datos medidos, no por intuición.
- Qué mejorarías para producción. -->
