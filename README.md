# Ecosistema de Automatización IA — Monitor de Boletín Oficial

Sistema autónomo que monitorea diariamente el Boletín Oficial de la República Argentina, detecta novedades fiscales/impositivas relevantes para un negocio de e-commerce, las clasifica con IA, genera un resumen ejecutivo de las que impactan al negocio, solicita aprobación humana (HITL) antes de comunicarlas y deja registro completo en base de datos con manejo de errores.

## Caso de uso

Un negocio de e-commerce necesita enterarse el mismo día de cualquier norma fiscal que lo afecte (IVA, facturación electrónica, IIBB, retenciones, monotributo). Hoy eso implica que un Analista de Impuestos lea el Boletín Oficial todas las mañanas. El flujo automatiza la lectura, la clasificación y la redacción del resumen ejecutivo, y deja al humano únicamente la decisión de comunicar o no.

## Stack

| Categoría | Herramienta |
| :---- | :---- |
| Orquestador | n8n |
| Base de datos | Notion |
| Procesamiento IA | OpenAI (GPT-5-Nano) + Anthropic (Claude Sonnet 5) |
| Canal de salida | Slack |

## Arquitectura en una línea

`Trigger cron (L-V 8am)` → `Scraping Boletín Oficial` → `Clasificación GPT-5-Nano` → `Router ¿hay novedades?` → `Router ¿impacta a la compañía?` → `Resumen ejecutivo Claude Sonnet 5` → `HITL: aprobación en Slack` → `Router ¿se aprobó?` → `Notion + Slack`

Con rutas de error hacia la base "Log de Errores" en los 4 puntos críticos, sin interrumpir la ejecución del resto de las novedades del día.

## Archivos de este repositorio

| Archivo | Contenido |
| :---- | :---- |
| `Diagrama_de_Arquitectura_drawio.pdf` | Diagrama visual completo del flujo: triggers, routers, APIs, nodos de IA y destino de los datos |
| `Trabajo_Final.pdf` | Documentación completa. Contiene los 4 entregables escritos (ver índice abajo) |
| `Trabajo_Final.json` | JSON exportado del workflow de n8n, listo para importar |
| `/evidencia` | Screenshots del flujo funcionando, errores capturados y aprobación HITL en Slack |

### Índice de `Trabajo_Final.pdf`

| Sección | Criterio de la rúbrica que cubre |
| :---- | :---- |
| Documentación de Datos | Estructuras de datos documentadas (esquema de bases de Notion + contratos JSON entre integraciones) |
| Matriz de Costos y Optimización de Modelos de IA | Optimización de costos (matriz de decisión por tarea, ahorro de horas-hombre y ROI) |
| Seguridad y Resiliencia | Minimización de datos, rutas de error y punto de HITL |

El diagrama de arquitectura se entrega como archivo PDF independiente (`Diagrama_de_Arquitectura_drawio.pdf`).

## Enlaces obligatorios

- **Base de datos Notion (modo lectura):https://app.notion.com/p/3bb5ada6e01080f8957cf49936370f39?v=3bb5ada6e010806c9bd1000cf9fcb36b&source=copy_link
- **Dashboard de Control (público):https://app.notion.com/p/Dashboard-de-Control-Ecosistema-Fiscal-3bd5ada6e010800c826ce17428511666?source=copy_link

## Seguridad

Las credenciales de OpenAI, Anthropic, Notion y Slack se gestionan como *Credentials* nativas de n8n. El archivo `Trabajo_Final.json` publicado en este repositorio **no contiene claves de API**: solo referencias internas (`id` + `name`) que no son utilizables fuera de la instancia de n8n del autor.

## Cómo importar el flujo

1. En n8n: `Workflows` → `Import from File` → seleccionar `Trabajo_Final.json`.  
2. Configurar las credenciales propias en los nodos de OpenAI, Anthropic, Notion y Slack.  
3. Reemplazar los `dataSourceId` de los nodos de Notion por los de las bases propias.  
4. Activar el workflow (el trigger corre de lunes a viernes a las 8:00, cron `0 8 * * 1-5`).

