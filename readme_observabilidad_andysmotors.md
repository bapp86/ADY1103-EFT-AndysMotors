# Observabilidad Integral y FinOps — AndysMotors (EFT ADY1103)

Solución de observabilidad *full-stack* (métricas, logs centralizados, alertas automatizadas y análisis financiero) diseñada para mitigar las brechas detectadas en el incidente **INC-2026-1114** (*Feria de Usados Certificados*), que ocasionó una pérdida real de **CLP 154.843.440** y un tiempo de detección (**MTTD**) de **3 horas y 8 minutos (188 minutos)**.

---

## 1. Arquitectura de la Solución

La arquitectura se desplegó sobre AWS (`us-east-1`, instancia EC2 `t3.medium` — `i-0c0794a3ade9a855a`) combinando monitoreo técnico/de negocio en tiempo real con centralización de logs y alertamiento nativo en la nube:

* **Recolección de Métricas (Prometheus):** Scraping activo de **10/10 targets en estado `UP`**, cubriendo las 6 plataformas de negocio (`web`, `stock`, `agenda`, `crm`, `pagos`, `gateway`), balanceador de carga (`haproxy`), base de datos (`postgres_exporter`), servidor (`node_exporter`) y el propio `prometheus`.
* **Visualización (Grafana):** 3 tableros especializados por audiencia:
  1. `AndysMotors - Infraestructura`: Salud del servidor, conexiones PostgreSQL, métricas RED y latencia p95 hacia dependencias externas.
  2. `AndysMotors - Negocio`: Conversión de agendamientos, vinculación CRM, resultados de pagos y monto transado aprobado.
  3. `AndysMotors - Costos y Pérdidas`: Ritmo de pérdida financiera en tiempo real (CLP/min), acumulado del incidente y contraste FinOps/ROI.
* **Logs Centralizados y Alertamiento (AWS CloudWatch + SNS):**
  * **CloudWatch Agent** enviando logs estructurados JSON de los microservicios al grupo `/andysmotors/aplicacion` con política de retención FinOps de **14 días**.
  * **Metric Filter (`FiltroErroresYAdvertencias`):** Patrón `{ $.nivel = "error" || $.nivel = "warn" }` publicando en `AndysMotors/Observabilidad / EventosCriticosLogs`.
  * **Alarma (`AndysMotors-Alarma-Incidentes-Logs`):** Disparo automático con umbral `>= 5` eventos en `1 minuto`, conectado al tópico **Amazon SNS** (`andysmotors-alertas-criticas`) con notificación por correo electrónico.
  * **Dashboard Unificado (`AndysMotors-Dashboard-Unificado`):** Panel en CloudWatch con tendencia de eventos críticos (línea de umbral en `5`), contador numérico y tabla de CloudWatch Logs Insights.

---

## 2. Validación del Incidente Simulado (`INC-2026-1114`)

Se ejecutó el simulador `simular_incidente.py --velocidad 12` (duración real de 31 minutos, bitácora `bitacora_incidente_20261211-160739.csv`) reproduciendo las 5 fallas en cascada: `agenda_silenciosa`, `db_lenta`, `gateway_lento`, `crm_huerfano` y `gateway_rechazos`.

### Reducción del Tiempo de Detección (MTTD Real)

| Hito del Incidente | Hora UTC | Hora Chile | Evidencia |
| :--- | :--- | :--- | :--- |
| Inicio de falla `agenda_silenciosa` (Agenda 2.3.0 responde `201` sin persistir) | `16:13:39` | `13:13:39` | Bitácora CSV (`simular_incidente.py`) |
| Transición `OK -> ALARM` y envío de correo **Amazon SNS** | `16:14:14` | `13:14:14` | Alarma CloudWatch (`10.0` eventos en `16:13:00`) + Correo SNS |
| **MTTD medido con la solución** | **35 segundos** | — | **Reducción > 99%** frente a los **188 min** del post-mortem |

### Hallazgos Técnicos y de Negocio Validados

1. **Detección de fallas silenciosas (Minuto 6):** Mientras la infraestructura marcaba CPU/RAM normales y disponibilidad HTTP en `100%`, el tablero de **Negocio** cayó inmediatamente a **0%** en *Éxito de Agendamientos* y CloudWatch disparó la alerta SNS en **35 segundos**.
2. **Degradación en cascada y dependencias externas (Minutos 10–18):** Las curvas PromQL y el tablero de **Infraestructura** aislaron el cuello de botella en `gateway-externo` y `pagos` con latencia **p95 > 9 segundos** (cruzando los umbrales de 2 s y 3 s), mientras la vinculación CRM cayó a **0%** y los rechazos de pagos escalaron a **~44%** (`141` rechazados vs. `181` aprobados).

---

## 3. Análisis FinOps y Retorno de Inversión (ROI)

### Gobierno de Costos en AWS
* **Etiquetado (Tagging) aplicado:** Todos los recursos críticos fueron etiquetados con `Proyecto=AndysMotors`, `Entorno=Produccion-Lab`, `Componente=Observabilidad` y `CentroCosto=TI-Operaciones`.
* **Optimización de almacenamiento:** Retención de logs acotada a **14 días** en `/andysmotors/aplicacion` para evitar crecimiento indefinido de costos en CloudWatch Logs.

### Contraste Financiero

| Concepto | Monto (CLP) | Observación |
| :--- | ---: | :--- |
| **Costo mensual de observabilidad** | `CLP 37.544` | Instancia + CloudWatch Logs/Métricas/Alarmas/SNS |
| **Costo anual proyectado de observabilidad** | `CLP 450.528` | Menos del **0,3%** del costo de un solo incidente |
| **Pérdida real de 1 incidente (`INC-2026-1114`)** | `CLP 154.843.440` | Cifra oficial documentada en `POST-MORTEM.md` |

> **Nota sobre la simulación:** En el tablero de *Costos y Pérdidas* el acumulado simulado alcanzó `CLP 639.284.579` debido a la compresión temporal (`--velocidad 12`) y la ráfaga sintética de campaña (`+9 req/s`). El cálculo de ROI y la toma de decisiones ejecutivas se anclan a la cifra real del post-mortem (`CLP 154,8 millones`).

---

## 4. Mejoras Propuestas (Alert Tuning)

Durante la simulación se observaron ráfagas puntuales de `9.0` eventos `warn`/`error` en la apertura (`16:08 UTC`) y cierre (`16:39 UTC`). Como evolución natural a producción se recomienda:
* Ajustar el umbral de la alarma general de `5` a **`12–15` eventos/minuto** (o exigir `2 de 2` períodos) para eliminar fatiga de alertas.
* Crear un filtro métrico dedicado al patrón crítico `"agendamiento descartado sin persistir"` con umbral estricto (`>= 3` en 1 min) para garantizar cero falsos positivos.

---

## 5. Estructura del Repositorio

```text
├── README.md
├── dashboards/
│   ├── infraestructura.json
│   ├── negocio.json
│   └── costos-y-perdidas.json
├── config/
│   ├── prometheus.yml
│   ├── docker-compose.yml
│   └── amazon-cloudwatch-agent.json
└── evidencias/
    ├── bitacora_incidente_20261211-160739.csv
    ├── capturas_aws_prometheus/
    └── gifs_grafana/
```