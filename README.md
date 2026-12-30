# Chat con LLM para analizar la reputación de hoteles

Chat que pregunta qué hotel o destino canario quieres analizar, en qué periodo y sobre qué aspecto, y devuelve un análisis con recomendaciones a partir de opiniones de TripAdvisor.

Lo desarrollé en octubre de 2025 como prueba técnica para un proceso de selección, con n8n y un LLM (modelo de lenguaje), Google Gemini.

**[▶ Ver el chat funcionando (vídeo, 3 min, sin sonido)](./demo-agente-hoteles.mp4)**

## Estado

Proyecto terminado y archivado. El flujo de n8n estaba en una cuenta de prueba que ya no existe y no está en este repositorio. Por eso la interfaz se abre, pero el chat responde con un error de conexión. El vídeo muestra cómo funcionaba.

## Qué hace

- Guía la conversación hasta reunir los cuatro datos que necesita: tipo, nombre, periodo y aspecto.
- Acepta todos los datos en un solo mensaje, por ejemplo: «quiero analizar el hotel botánico la comida el último mes».
- Orienta al usuario cuando la consulta es ambigua.
- Calcula el porcentaje de opiniones positivas, neutras y negativas.
- Redacta un resumen con aspectos positivos, críticas y recomendaciones.

## Cómo funciona

```mermaid
flowchart LR
    U[Interfaz web] -- POST: session_id + mensaje --> W[Webhook de n8n]
    W --> X[Código: extraer parámetros]
    X <--> S[(Google Sheets:<br/>estado de la sesión)]
    X --> D{¿Datos completos?}
    D -- No --> C[Gemini: conversación]
    D -- Sí --> T[API de opiniones]
    T --> F[Código: filtrar y calcular métricas]
    F --> A[Gemini: análisis]
    C --> R[Respuesta al chat]
    A --> R
```

El código extrae los datos y calcula las métricas, y el LLM solo redacta. Así los porcentajes no dependen de lo que genere la IA.

El detalle de cada paso está en [ARQUITECTURA_SISTEMA.md](./ARQUITECTURA_SISTEMA.md).

## Tecnologías

- **Orquestación:** n8n (webhook, nodos de código en JavaScript, nodos de IA)
- **LLM:** Google Gemini
- **Estado de la conversación:** Google Sheets
- **Interfaz:** HTML, CSS y JavaScript, sin dependencias

## Ver la interfaz en local

```bash
git clone https://github.com/NahuelArg/agent_conversational.git
cd agent_conversational
python3 -m http.server 8000
```

Abre `http://localhost:8000`. El panel «Casos de Prueba» contiene cinco conversaciones automáticas: hotel concreto, destino, comparación, consulta ambigua y datos insuficientes. Para que respondan hace falta un flujo de n8n propio y poner su dirección en `WEBHOOK_URL`, dentro de `index.html`.

## Limitaciones y mejoras

- **Filtrado de opiniones:** en el vídeo, el LLM avisa de que las opiniones recibidas no hablan de la comida del hotel pedido. Si no hay suficientes opiniones relevantes, el flujo debería decirlo antes de llamar al LLM.
- **Seguridad de la interfaz:** los mensajes se insertan con `innerHTML`. Habría que usar `textContent` para evitar inyección de código (XSS).
- **Copia del flujo:** exportar el flujo de n8n al repositorio desde el principio habría evitado perderlo.
- **Persistencia:** Google Sheets sirve para un prototipo. Para más usuarios, pasaría las sesiones a PostgreSQL.

## Licencia

MIT
