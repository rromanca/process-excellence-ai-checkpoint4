# Process Excellence AI — Checkpoint 4

**Autor:** Rodrigo Román Cassano · **Curso:** IA Automation — Automatización Avanzada (Coderhouse)

## 1. Objetivo

Sistema multiagente de mejora continua que recibe consultas por chat o Gmail, conserva el contexto de cada sesión y delega el diagnóstico o la planificación a especialistas. El checkpoint incorpora integraciones nativas con Zoho CRM, Gmail y Slack mediante OAuth2, manteniendo la aprobación humana antes de enviar respuestas por correo.

## 2. Arquitectura

```mermaid
flowchart TD
    G[Gmail Trigger] --> F{Respuesta automática?}
    F -->|Sí| X[Fin]
    F -->|No| V[Normalizar y validar entrada]
    V --> C[Buscar contacto en Zoho CRM]
    C --> E{Existe?}
    E -->|Sí| U[Actualizar contacto]
    E -->|No| N[Crear contacto]
    U --> I[Unificar consulta]
    N --> I
    H[Chat Trigger] --> I
    I --> M[Memoria híbrida: Airtable y Data Tables]
    M --> A[Manager]
    A --> D[Worker 1: diagnóstico]
    A --> P[Worker 2: planificación]
    A --> S[Escalamiento humano]
    D --> R[Integrar respuesta]
    P --> R
    S --> R
    R --> K{Canal}
    K -->|Chat| T[Responder en chat]
    K -->|Gmail| B[Crear borrador Gmail]
    B --> L[Preparar payload y notificar Slack]
    L --> J[Revisión y envío manual]
    R --> Q[Actualizar memoria e historial]
```

El diagrama representa el recorrido principal; los JSON incluyen las ramas de contingencia. El Manager tiene 65 nodos, Worker 1 tiene 7 y Worker 2 tiene 6. Los especialistas reciben `session_id`, `problema` y `contexto`. El Manager tiene un timeout de 120 segundos y los Workers de 60 segundos.

## 3. Integraciones y autenticación

| Servicio | Autenticación | Operaciones utilizadas |
|---|---|---|
| Zoho CRM | Custom OAuth2 | Lectura, creación y actualización de contactos |
| Gmail | Managed OAuth2 | Recepción de mensajes y creación de borradores |
| Slack | Managed OAuth2 | Publicación de notificaciones y alertas |

Las tres conexiones fueron verificadas funcionalmente. Los conectores no mostraron un campo editable de scopes. Se limitaron las operaciones del workflow a las necesarias, pero no se verificó el alcance efectivo de los permisos OAuth2 ni se afirma cumplimiento pleno del mínimo privilegio.

### Evidencias de conectividad

**Listado general de credenciales**

![Credenciales OAuth2](./01_credentials_oauth2.png)

**Zoho CRM — OAuth2**

![Zoho CRM](./02_zoho_oauth2.png)

**Gmail — OAuth2**

![Gmail](./03_gmail_oauth2.png)

**Slack — OAuth2**

![Slack](./04_slack_oauth2.png)


## 4. Prevención de loops, duplicados y errores

- **Anti-loop:** inmediatamente después del Gmail Trigger, un IF detecta asuntos Auto-reply, Out of office, Undeliverable, remitentes no-reply y otros patrones automáticos, incluyendo encabezados Auto-Submitted. La rama positiva finaliza sin generar respuesta.
- **Validación de entrada (prevención de 400):** se normalizan remitente, asunto, texto, identificadores de mensaje e hilo; se comprueba el formato del correo y la presencia de campos obligatorios antes de consultar el CRM.
- **Prevención de duplicados (mitigación de 409):** se consultan contactos en Zoho y se compara el correo normalizado. Si existe una coincidencia, se actualiza el registro; si no existe, se crea. Se rechazan coincidencias múltiples. No se garantiza atomicidad ante concurrencia.
- **Contingencias:** los errores de integración se derivan a notificaciones Slack; las fallas iniciales de memoria impiden continuar con el análisis y generan una respuesta de contingencia por el canal correspondiente.
- **Payload Slack:** un nodo Edit Fields prepara los campos `From`, `Subject` y `BodyText`, este último con la respuesta propuesta. Se excluyen los demás campos JSON. La exclusión efectiva de binarios no fue comprobada por separado.

## 5. Human-in-the-Loop (HITL)

El nodo `Gmail - Crear Borrador` utiliza el recurso Draft, con destinatario y Thread ID dinámicos. El workflow no contiene nodos de envío automático de Gmail. Slack informa al equipo que existe un borrador pendiente de revisión. Una persona debe revisar, corregir y enviar manualmente la respuesta. Los especialistas generan recomendaciones, no ejecutan cambios operativos.

## 6. Memoria híbrida

Airtable conserva el resumen consolidado y estado del caso. Las Data Tables de n8n almacenan los intercambios recientes. Al superar cinco intercambios se activa la sumarización; el historial se reinicia tras verificar la persistencia. El contexto se inyecta mediante delimitadores y reglas que lo tratan como datos, no como instrucciones. Las sesiones Gmail se identifican por `gmail:<remitente>:<thread_id>`, separadas de las sesiones de chat.

## 7. Validación funcional

Pruebas realizadas en la instancia original, antes de anonimizar la exportación pública.

| Prueba | Escenario | Ejecución | Resultado observado |
|---|---|---|---|
| P01 | Regresión Chat | 433 | Diagnóstico e historial correctos |
| P02 | Contacto existente | 435 | Actualización, planificación, borrador y Slack |
| P03 | Contacto nuevo | — | Creación y diagnóstico |
| P04 | Auto-reply | 439 | Bloqueado |
| P05 | Out of office | 440 | Bloqueado |
| P06 | Undeliverable | 441 | Bloqueado |
| P07 | Remitente no-reply | 442 | Bloqueado |
| P08 | Cuerpo vacío | 444 | Entrada rechazada |
| P09 | Error CRM | 447 | Contingencia tras corrección detectada en 445 |
| P10 | Error al crear borrador | 450 | Error de destinatario detectado y contingencia |
| P11 | Error inicial de memoria | 452 | Fallback, borrador de contingencia y alertas |
| Regresión final | Flujo restaurado | 453 | Planificación, borrador sin enviar y Slack |

Se verificó adicionalmente que Zoho no presentaba contactos duplicados tras las pruebas. Los ensayos no constituyen una certificación de seguridad ni una prueba de carga.

## 8. Importación y configuración

Los tres archivos JSON se encuentran en el repositorio. Son copias anonimizadas: no contienen las credenciales operativas ni los datos de prueba fijados. Importar no equivale a ejecutar sin configuración.

1. Importar primero `worker_1_diagnostico.json` y `worker_2_planificacion.json`, luego `checkpoint4_rodrigo_roman_cassano.json` en n8n.
2. Configurar las credenciales de OpenAI, Google Sheets, Airtable, Zoho CRM, Gmail y Slack en la instancia de destino.
3. En los nodos `Manager - Ejecutar Worker 1/2`, seleccionar los Workers recién importados; conservar el mapeo de los tres campos de entrada.
4. Crear o seleccionar el catálogo Google Sheets `Metodologias` con las seis metodologías: 5 Porqués, Ishikawa, Pareto, PDCA, DMAIC y 5S, incluyendo aplicaciones y criterios de uso.
5. Crear la tabla Airtable `Memoria de Sesiones` y seleccionar la base y tabla en todos los nodos correspondientes. Crear también la Data Table `Process Excellence AI - Memoria Temporal`.
6. Seleccionar el canal Slack autorizado en todos los nodos Slack y vincular el buzón de pruebas Gmail y el CRM Zoho. Reemplazar todos los marcadores `RECONFIGURE_*` por recursos propios mediante la interfaz de n8n.
7. Mantener el Manager inactivo hasta completar las verificaciones. Ejecutar pruebas con datos ficticios y un contacto de prueba preexistente, sin información personal o corporativa real.

### Esquema de Airtable

| Campo | Tipo |
|---|---|
| Session_ID | Texto de una línea, campo primario |
| Nombre del usuario | Texto de una línea |
| Fecha de actualización | Last modified time |
| Resumen consolidado | Texto largo |
| Estado del caso | Selección única |
| Datos clave | Texto largo |

Estados: Nuevo, En diagnóstico, En planificación, Pendiente de validación humana, Escalado y Cerrado.

### Esquema de Data Table

| Campo | Tipo |
|---|---|
| session_id | String |
| record_id | String |
| exchange_count | Number |
| history_json | String |
| last_execution_id | String |

## 9. Limitaciones conocidas

- Los scopes efectivos de OAuth2 no fueron verificados.
- La búsqueda CRM con Always Output Data desactivado puede detenerse si el CRM está completamente vacío.
- Se rechazan múltiples consultas válidas en una misma ejecución para evitar mezclar sesiones; no se implementó recuperación automática de ese lote.
- La búsqueda previa no garantiza ausencia de duplicados ante creaciones concurrentes ni idempotencia global por Message ID.
- No todas las fallas posibles del Manager y de memoria tienen contingencia específica.
- La importación efectiva de las copias anonimizadas en otra instancia está pendiente de comprobar.

**Estado:** implementación funcional validada en la instancia original; exportación pública preparada para reconfiguración y validación en destino.
