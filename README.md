# Observabilidad integral para AndysMotors — Informe técnico ejecutivo

**Evaluación Final Transversal · ADY1103 Monitoreo y Observabilidad · DuocUC**
**Autora:** Valentina Ochoa · **Incidente analizado:** INC-2026-1114 «Sábado de agendas fantasma» · **Fecha:** diciembre 2026
**Repositorio:** <https://github.com/valentina-ochoa/EFT-ADY1103-AndysMotors>

---

## Declaración de uso de IA

**Sí se utilizó inteligencia artificial.** La herramienta fue **Claude (Anthropic)**, usada como asistente de apoyo durante la evaluación: me guió paso a paso en el despliegue y la configuración del entorno en AWS, me ayudó a interpretar salidas de terminal y errores, a revisar y ordenar el repositorio (estructura, archivos duplicados, ausencia de credenciales) y a redactar y estructurar este informe a partir de la pauta de la evaluación, el post-mortem del caso y mis propias capturas y cifras. Los *prompts* fueron consultas en lenguaje natural de ese tipo; por ejemplo: revisar el estado del repositorio y ordenar en una sola simulación las evidencias de las dos ejecuciones, indicar dónde ubicar las imágenes y el video de evidencia, y generar el informe incorporando la sección de costos, el enlace al repositorio y mis evidencias.

La infraestructura, la ejecución de las simulaciones, las capturas de pantalla y todas las cifras provienen de mi propio entorno AWS Learner Lab.

---

## Índice

1. [Introducción](#1-introducción)
2. [Planteamiento del problema](#2-planteamiento-del-problema)
3. [Objetivos de la observabilidad](#3-objetivos-de-la-observabilidad)
4. [Desarrollo de la solución](#4-desarrollo-de-la-solución)
   - 4.1 [Arquitectura y selección de herramientas](#41-arquitectura-y-selección-de-herramientas)
   - 4.2 [Métricas de infraestructura (Prometheus + PromQL)](#42-métricas-de-infraestructura-prometheus--promql)
   - 4.3 [Instrumentación y logs](#43-instrumentación-y-logs)
   - 4.4 [Alarmas y notificaciones](#44-alarmas-y-notificaciones)
   - 4.5 [Umbrales de alerta](#45-umbrales-de-alerta)
   - 4.6 [Estrategia FinOps](#46-estrategia-finops)
   - 4.7 [Dashboards y evidencias dinámicas](#47-dashboards-y-evidencias-dinámicas)
   - 4.8 [La simulación: una prueba, dos ejecuciones, dos zonas horarias](#48-la-simulación-una-prueba-dos-ejecuciones-dos-zonas-horarias)
   - 4.9 [Estructura del repositorio y reproducción](#49-estructura-del-repositorio-y-reproducción)
5. [Conclusiones](#5-conclusiones)
6. [Anexo: mapa de evidencias](#anexo-mapa-de-evidencias)

---

## 1. Introducción

**AndysMotors** comercializa vehículos nuevos y usados en cinco sucursales (Santiago Centro, Providencia, Maipú, Concepción y Viña del Mar). Su sitio web no vende: permite consultar el catálogo, solicitar contacto y **agendar visitas**. La venta la cierra un ejecutivo en el **CRM**, y la reserva o el pie se cobra en la plataforma de **Pagos**, que autoriza cada transacción con un proveedor externo. El día del incidente se realizaba la **Feria de Usados Certificados**, la campaña comercial más importante del semestre.

La operación se apoya en seis plataformas, publicadas a través de un balanceador HAProxy:

| Plataforma | Rol de negocio | Puerto de métricas |
|---|---|---|
| `web` | Sitio público y catálogo | 8081 |
| `stock` | Inventario de vehículos | 8082 |
| `agenda` | Agendamiento de visitas | 8083 |
| `crm` | Oportunidades de venta y clientes | 8084 |
| `pagos` | Cobros | 8085 |
| `gateway` | Pasarela al proveedor externo de pagos | 8086 |

La infraestructura del laboratorio se desplegó en AWS (Learner Lab, `us-east-1`) con Terraform: una instancia **borde** (HAProxy) y una instancia **app** (plataformas, PostgreSQL —que reproduce la base de datos central— y el stack de monitoreo), ambas `t3.medium`.

---

## 2. Planteamiento del problema

### 2.1 Qué pasó

Resumen del post-mortem **INC-2026-1114 «Sábado de agendas fantasma»**:

| Campo | Valor |
|---|---|
| Severidad | **Nivel 1 (crítico)**: impacto directo en ventas, en varias sucursales y en horario comercial |
| Fecha | Sábado 14 de noviembre de 2026 (Feria de Usados Certificados) |
| Ventana de impacto | 10:12 a 14:50 (hora de Chile continental) |
| Detección | 13:20, por el **reclamo de una sucursal**, no por una alerta |
| Plataformas afectadas | Agenda, CRM, Pagos, base de datos central (RDS) y proveedor externo de pagos |
| Cierre | 15:10 |

Durante casi cinco horas de la jornada de mayor tráfico, **cuatro fallas se encadenaron sin que ninguna alerta se disparara**:

1. Un despliegue de **Agenda** (versión 2.3.0) dejó de guardar los agendamientos, pero siguió respondiendo `201 Created`: los clientes recibían su confirmación y llegaban a sucursales que no los esperaban.
2. Una consulta de exportación de Marketing, **sin índice** y ejecutada sobre la base primaria, degradó la base de datos y sumó latencia a todas las plataformas.
3. El **proveedor externo de pagos** se volvió lento y luego empezó a rechazar casi la mitad de las autorizaciones.
4. Para aliviar la base de datos se desactivó un proceso del **CRM**, y las oportunidades quedaron **sin cliente asociado**.

Cronología (hora de Chile; la simulación reproduce esta misma línea de tiempo con el reloj acelerado, ver [§4.8](#48-la-simulación-una-prueba-dos-ejecuciones-dos-zonas-horarias)):

| Hora | Evento | Tipo |
|---|---|---|
| 09:00 | Abren las sucursales, comienza la Feria | hito |
| **10:12** | **Agenda 2.3.0: responde 201 sin guardar** (`agenda_silenciosa`) | **falla de negocio silenciosa** |
| 10:30 | Correo masivo de la campaña: el tráfico sube ~2,5 veces | tráfico |
| 11:05 | Reporte de Marketing sin índice en la BD primaria (`db_lenta`): +300 a 900 ms por consulta | falla de rendimiento |
| 11:40 | El proveedor de pagos se satura (`gateway_lento`): de ~250 ms a 3–8 s por autorización | falla de dependencia |
| 12:10 | Se desactiva la vinculación cliente–oportunidad (`crm_huerfano`) | falla de datos |
| 12:30 | El antifraude del proveedor rechaza ~45 % de las autorizaciones, frente a un 4 % normal (`gateway_rechazos`) | falla de dependencia |
| 12:45 | Las cajas reportan pagos lentos; ticket P3 atribuido al proveedor, **sin escalar** | hito |
| **13:20** | **DETECCIÓN:** la sucursal Maipú reporta 9 clientes con confirmación que no figuran en la agenda | **detección manual** |
| 13:35 | Se declara Nivel 1 y se abre la sala de crisis (11 personas) | hito |
| 13:50 – 14:35 | Se revierten `db_lenta` (13:50), `gateway_lento` (14:05), `gateway_rechazos` (14:20) y `crm_huerfano` (14:35) | mitigación |
| 14:50 | Rollback de Agenda a la versión 2.2.4 | resolución |
| 15:10 | Cierre del incidente y comienzo del recontacto de clientes | hito |

| Indicador de respuesta | Valor |
|---|---:|
| **MTTD** (tiempo hasta detectar, desde 10:12) | **3 h 08 min** |
| MTTA (tiempo hasta reconocer y declarar Nivel 1) | 15 min |
| **MTTR** (tiempo hasta restablecer, desde 10:12) | **4 h 38 min** |
| **Alertas automáticas disparadas** | **0** |

El problema central es de **detección**: la falla de negocio estuvo activa **3 h 8 min** antes de que alguien la notara, y quien la notó fue un cliente en una sucursal, no un sistema.

### 2.2 Impacto

**Impacto operativo**

| Plataforma | Síntoma | Ventana | Volumen afectado |
|---|---|---|---|
| Agenda | Agendamientos confirmados al cliente pero no guardados | 10:12 – 14:50 | **486 agendamientos** |
| CRM | Oportunidades creadas sin cliente asociado | 12:10 – 14:35 | **163 oportunidades** |
| Pagos | Autorizaciones lentas, rechazadas o con error | 11:40 – 14:20 | **229 de 412 pagos** fallidos (55,6 %) |
| Todas (vía BD) | Latencia agregada de 300 a 900 ms por consulta | 11:05 – 13:50 | Transversal |

Los agendamientos perdidos se repartieron así: Santiago Centro 131, Providencia 112, Maipú 97, Viña del Mar 81 y Concepción 65.

**Impacto económico.** Parámetros entregados por la Gerencia Comercial (post-mortem §4.2), base de todas las valorizaciones de este informe:

| Parámetro | Valor |
|---|---:|
| Ticket promedio de una venta | 14.800.000 CLP |
| Margen bruto por venta (9 %) | 1.332.000 CLP |
| Conversión agendamiento → venta | 21 % |
| Conversión oportunidad en CRM → venta | 14 % |
| Conversión reserva pagada → venta | 85 % |
| Tasa normal de rechazo de pagos | 4 % |
| Tipo de cambio de referencia | 1 US$ = 950 CLP |

Valor esperado de cada evento perdido (margen × conversión): **279.720 CLP** por agendamiento no guardado, **186.480 CLP** por oportunidad sin cliente y **1.132.200 CLP** por reserva que no se pudo pagar.

| Concepto | Cálculo | CLP |
|---|---|---:|
| Agendamientos perdidos definitivamente | 486 − 214 recuperados = 272 × 279.720 | 76.083.840 |
| Oportunidades nunca recontactadas | 163 huérfanas, 40 % sin recontacto = 65 × 186.480 | 12.121.200 |
| Reservas perdidas por pagos fallidos | 229 − 16 esperables = 213 en exceso; 22 % abandonó = 47 × 1.132.200 | 53.213.400 |
| **Subtotal de ventas perdidas** | | **141.418.440** |
| Costos operativos (sala de crisis, recontacto y compensaciones) | 825.000 + 1.900.000 + 10.700.000 | 13.425.000 |
| **Impacto directo total** | | **154.843.440** (≈ 162.993 US$) |

Estas cifras no incluyen el daño reputacional: en las 48 horas siguientes, el perfil de Google de la empresa recibió 38 reseñas de una estrella que mencionan «llegué a mi hora y no tenían mi reserva».

**Lo que mostraron los dashboards en la simulación.** El panel «Costos y Pérdidas» estimó en vivo, con una ventana móvil de 15 minutos, los tres componentes de la pérdida:

| Componente | Estimación en el pico de la ejecución 1 |
|---|---:|
| Visitas agendadas que no se guardaron | 165.764.904 CLP |
| Oportunidades de venta sin cliente asignado | 87.305.499 CLP |
| Pagos fallidos sobre lo normal | 20.581.622 CLP |
| **Pérdida total estimada (ventana de 15 min)** | **273.652.025 CLP** |

*(Captura: [`grafana-20.png`](evidencias/capturas/grafana/grafana-20.png).)* El simulador comprime el tiempo y genera pocas peticiones por segundo, por lo que sus cifras sirven para demostrar que los dashboards y la alarma detectan cada falla, **no para dimensionar la pérdida**: como indica el propio post-mortem, la proyección financiera ([§4.6](#46-estrategia-finops)) usa las cifras del incidente real.

### 2.3 Acuerdos e indicadores de nivel de servicio afectados

Niveles de servicio corporativos de Andys Motors (horario comercial 09:00–19:00) frente a lo ocurrido:

| Indicador (SLI) | SLO | SLA | Incidente real (post-mortem) | Simulación (dashboards) | Evidencia |
|---|---|---|---|---|---|
| **Éxito de negocio:** agendamientos confirmados en BD ÷ solicitados | ≥ 99 % | ≥ 98 % | **0 %** entre 10:12 y 14:50 → incumplido | **0,0 %** guardados; entre 368 y 470 clientes con agenda confirmada que no quedó guardada | [`grafana-17`](evidencias/capturas/grafana/grafana-17.png), [`grafana-18`](evidencias/capturas/grafana/grafana-18.png) |
| **Latencia p95** por plataforma | ≤ 2 s | ≤ 3 s | Pagos **7,4 s** (incumplido); sitio web 1,9 s (al límite) | `gateway` y `pagos` ≈ 9–10 s (el proveedor externo llega a 9,65 s); `crm` ~1 s; `agenda` en milisegundos | [`grafana-19`](evidencias/capturas/grafana/grafana-19.png), [`grafana-15`](evidencias/capturas/grafana/grafana-15.png) |
| **Disponibilidad técnica:** respuestas no‑5xx ÷ totales | ≥ 99,5 % | ≥ 99,0 % | **98,6 %** (Pagos 85,9 %) → incumplido | 99,96 % (Agenda seguía respondiendo 201) | [`grafana-19`](evidencias/capturas/grafana/grafana-19.png) |
| Pagos rechazados o con error | 4 % es lo normal | — | 55,6 % de pagos fallidos (229 de 412) | 4,6 % → **17,3 %** en el pico (≈ 4× lo normal) | [`grafana-17`](evidencias/capturas/grafana/grafana-17.png), [`grafana-18`](evidencias/capturas/grafana/grafana-18.png) |

El presupuesto de error mensual de los tres SLO se **consumió completo en un solo día**, y por política interna se congelaron los despliegues hasta fin de mes.

### 2.4 Por qué nadie lo vio: la ceguera técnica

Todos los componentes estaban «sanos» desde el punto de vista de la infraestructura:

| Lo que se miraba | Lo que mostraba | Lo que realmente pasaba |
|---|---|---|
| CPU de EC2 y de RDS | Máximo 46 % y 71 %, sin alarma | La base estaba lenta por una consulta, no por CPU |
| *Health checks* `/health` | `200 OK` en las seis plataformas | `/health` dice que el **proceso** vive, no que el **negocio** funcione |
| Balanceador HAProxy | Todos los *backends* en verde | Agenda respondía `201` sin guardar nada |
| Logs de Agenda | Cientos de «agendamiento descartado sin persistir» | Estaban en un archivo local que nadie leía |

La única alarma existente era `CPUUtilization > 80 %`. Las señales sí existían: `agendamientos_confirmados_total` se quedó **plana** desde las 10:12 mientras `agendamientos_solicitados_total` seguía subiendo, y las aplicaciones ya exponían esas métricas en `/metrics`, pero **nadie las recolectaba, graficaba ni alertaba**. La simulación reproduce el mismo patrón: la disponibilidad técnica marcó 99,96 % mientras el 100 % de las agendas se perdía.

Por eso la solución **no puede ser solo de infraestructura**: necesita métricas de negocio (¿cuántas agendas se confirman frente a cuántas se guardan?), logs centralizados y una lectura de costos que traduzca la falla a pesos.

---

## 3. Objetivos de la observabilidad

| # | Objetivo | Cómo se mide |
|---|---|---|
| O1 | **Detectar** fallas silenciosas de negocio en minutos, no en horas | Tiempo entre la activación de la falla y la alarma (ver [§4.4](#44-alarmas-y-notificaciones)) |
| O2 | **Ver la infraestructura** con métricas propias (CPU, RAM, latencia p95, errores 5xx, targets activos) | 9 targets recolectados cada 15 s; 4 consultas PromQL |
| O3 | **Distinguir** una falla técnica de una de negocio, correlacionando métricas con logs | Tres dashboards (Infraestructura, Negocio, Costos y Pérdidas) + dashboard unificado en CloudWatch |
| O4 | **Notificar** automáticamente al equipo de soporte | Alarma de CloudWatch → SNS → correo |
| O5 | **Traducir el incidente a pesos** y justificar la inversión (FinOps) | Costo de observabilidad vs. pérdida real del post-mortem |
| O6 | **Atribuir cada gasto** de nube a un proyecto y responsable | Taxonomía de etiquetas en todos los recursos |

Estos objetivos materializan las acciones correctivas técnicas del post-mortem (AC-1 a AC-7):

| Acción del post-mortem | Dónde se cumple en este informe |
|---|---|
| **AC-1** Dashboard de Infraestructura (Prometheus, exporters, latencia y errores por plataforma, umbrales según SLO) | [§4.2](#42-métricas-de-infraestructura-prometheus--promql) y [§4.7](#47-dashboards-y-evidencias-dinámicas) |
| **AC-2** Dashboard de Negocio (agendamientos, oportunidades, pagos, en lenguaje ejecutivo) | [§4.3](#43-instrumentación-y-logs) y [§4.7](#47-dashboards-y-evidencias-dinámicas) |
| **AC-3** Dashboard de Costos y Pérdidas (pérdida en CLP en tiempo real junto al costo de la plataforma) | [§4.6](#46-estrategia-finops) y [§4.7](#47-dashboards-y-evidencias-dinámicas) |
| **AC-4** Logs centralizados en CloudWatch y dashboard unificado | [§4.3](#43-instrumentación-y-logs) |
| **AC-5** Alarma de negocio con notificación por SNS | [§4.4](#44-alarmas-y-notificaciones) |
| **AC-6** Etiquetado FinOps de los recursos | [§4.6 (a)](#46-estrategia-finops) |
| **AC-7** Proyección financiera: costo anual vs. pérdidas evitables | [§4.6 (d)](#46-estrategia-finops) |

Las acciones AC-8 a AC-10 (procesos de despliegue, réplica de lectura y pruebas de persistencia) son de proceso y desarrollo, y no forman parte del encargo técnico.

---

## 4. Desarrollo de la solución

### 4.1 Arquitectura y selección de herramientas

```mermaid
flowchart LR
    SIM[/"Simulador del incidente<br/>(script del docente)"/] --> HAP

    subgraph AWS["AWS · us-east-1 · VPC"]
        subgraph BORDE["EC2 andys-motors-borde (t3.medium)"]
            HAP["HAProxy<br/>:80 · métricas :8404"]
        end
        subgraph APP["EC2 andys-motors-app (t3.medium)"]
            PLAT["6 plataformas<br/>web · stock · agenda<br/>crm · pagos · gateway<br/>:8081–8086 /metrics"]
            PG[("PostgreSQL")]
            LOGS["/var/log/andysmotors/*.log"]
            NE["node_exporter :9100"]
            PROM["Prometheus :9090<br/>scrape 15 s · retención 7 d"]
            GRAF["Grafana :3000<br/>3 dashboards"]
            CWA["CloudWatch Agent"]
        end
        CWL[("CloudWatch Logs<br/>/andysmotors/plataformas")]
        CWM["Métrica personalizada<br/>AgendamientosDescartados"]
        ALM{{"Alarma<br/>andys-agendamientos-descartados"}}
        SNS["SNS<br/>andysmotors-alertas"]
        CWD["Dashboard CloudWatch<br/>andys-motors-unificado"]
        COST["Cost Explorer · Budgets<br/>Pricing Calculator · Tags"]
    end

    HAP --> PLAT
    PLAT --- PG
    PLAT --> LOGS
    PLAT -- "/metrics" --> PROM
    NE --> PROM
    HAP -- ":8404" --> PROM
    PROM --> GRAF
    LOGS --> CWA --> CWL --> CWM --> ALM --> SNS --> MAIL(["Correo de soporte"])
    CWL --> CWD
    CWM --> CWD
    COST -.-> GRAF
```

**Por qué esta combinación** (indicador de logro: seleccionar herramientas según las necesidades del negocio):

| Necesidad | Herramienta | Justificación |
|---|---|---|
| Métricas de infraestructura y de negocio casi en tiempo real, con lenguaje de consulta | **Prometheus + node_exporter** | Recolección *pull* cada 15 s, PromQL para agregar por plataforma, bajo costo (corre en la misma EC2). |
| Visualización orientada a operaciones, negocio y gerencia | **Grafana** | Semaforización por umbrales, paneles de distinto tipo, lenguaje distinto por audiencia. |
| Logs centralizados que **sobrevivan** a la caída del servidor y una alarma con notificación nativa | **CloudWatch Logs + Alarms + SNS** | Los logs salen de la EC2 al instante; la alarma y el correo no dependen del servidor que falla. |
| Control de costos y atribución | **Etiquetas (tags), Cost Explorer, Budgets, Pricing Calculator** | Servicios nativos de AWS, sin costo adicional relevante. |

Los **tres tipos de monitoreo** quedan correlacionados: lo que Grafana muestra como «agendamientos guardados 0 %» (negocio) se confirma en CloudWatch como 728 logs «agendamiento descartado sin persistir» (aplicación), mientras la CPU y la disponibilidad (infraestructura) siguen normales, y el panel de costos lo traduce a pesos.

### 4.2 Métricas de infraestructura (Prometheus + PromQL)

**Configuración** — [`monitoreo/prometheus.yml`](monitoreo/prometheus.yml) y [`monitoreo/docker-compose.yml`](monitoreo/docker-compose.yml), ambos comentados línea por línea.

- **Rotación de datos:** `--storage.tsdb.retention.time=7d`, con un volumen persistente para Prometheus.
- **Fuentes de origen (9 targets):** `prometheus` (1), `node` (1, `node_exporter`), `plataformas` (6, etiquetados con `plataforma=<nombre>`) y `haproxy` (1, en la otra instancia, por IP privada y puerto 8404).
- **Red:** los tres contenedores corren con `network_mode: host`, de modo que ven las plataformas en `localhost`.
- **Secretos:** la contraseña de Grafana se inyecta desde `${GRAFANA_PASSWORD}` en un `.env` que **no** se versiona (`.gitignore`).

<img src="evidencias/capturas/grafana/grafana-01.png" width="760" alt="Prometheus: Target health con los 9 targets UP">

*Prometheus → Status → Target health: los 9 targets en estado UP.*

**Consultas PromQL** — completas en [`monitoreo/consultas_promql.txt`](monitoreo/consultas_promql.txt):

| # | Propósito | Consulta | Resultado observado | Evidencia |
|---|---|---|---|---|
| 1 | Salud de la recolección | `sum(up)` | **9** | [`grafana-02`](evidencias/capturas/grafana/grafana-02.png) |
| 2 | CPU de la instancia (%) | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)` | 4,6 % en reposo → **14,5 %** en el incidente | [`grafana-03`](evidencias/capturas/grafana/grafana-03.png), [`grafana-14`](evidencias/capturas/grafana/grafana-14.png) |
| 3 | Memoria usada (%) | `100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))` | 29,6 % | [`grafana-04`](evidencias/capturas/grafana/grafana-04.png), [`grafana-21`](evidencias/capturas/grafana/grafana-21.png) |
| 4 | Latencia p95 por plataforma | `histogram_quantile(0.95, sum by (le, servicio) (rate(http_request_duration_seconds_bucket[1m])))` | 4,75 ms en reposo → **~9 s** en el incidente | [`grafana-05`](evidencias/capturas/grafana/grafana-05.png), [`grafana-15`](evidencias/capturas/grafana/grafana-15.png) |

Las consultas 2 y 4 usan agregaciones (`avg`, `sum by`, `histogram_quantile`) sobre `rate()` en ventanas de 1 minuto, lo que filtra el ruido de las muestras individuales. La 4 agrupa por `servicio` para **aislar qué plataforma degrada**, no solo que «algo» está lento.

<img src="evidencias/capturas/grafana/grafana-15.png" width="760" alt="PromQL p95 por servicio durante el incidente">

*Consulta 4 durante la ejecución 1: la latencia p95 de `pagos`/`gateway` se dispara hacia los 9 s a partir de ~01:22 UTC.*

### 4.3 Instrumentación y logs

**Métricas de negocio.** Las plataformas exponen en `/metrics` contadores propios del negocio, además de las métricas HTTP. En `agenda` se verifican (ver [`cloudwatch-01`](evidencias/capturas/cloudwatch/cloudwatch-01.png)):

- `agendamientos_solicitados_total` — visitas solicitadas por los clientes.
- `agendamientos_confirmados_total` — visitas efectivamente registradas en la base de datos.

La **diferencia** entre ambas es el SLI que la infraestructura no ve: cuando la Agenda 2.3.0 responde 201 sin guardar, las solicitadas siguen creciendo y las guardadas no.

**Logs.** Cada plataforma escribe en `/var/log/andysmotors/<plataforma>.log`. El **CloudWatch Agent** ([`cloudwatch/amazon-cloudwatch-agent.json`](cloudwatch/amazon-cloudwatch-agent.json)) los envía al grupo `/andysmotors/plataformas`, con **un flujo por plataforma** (6 flujos) y retención de 7 días.

<img src="evidencias/capturas/cloudwatch/cloudwatch-06.png" width="620" alt="CloudWatch Agent en estado running y configurado">

*El agente instalado (v1.300073.2), con la configuración validada y en estado `running`.*

**Dashboard unificado de CloudWatch** (`andys-motors-unificado`, [`cloudwatch-23`](evidencias/capturas/cloudwatch/cloudwatch-23.png)) con cinco paneles sobre los logs de las 6 plataformas:

| Panel | Qué muestra |
|---|---|
| Agendamientos confirmados al cliente pero **no guardados** (por minuto) | La métrica personalizada, con la línea de umbral (≥ 1) |
| Estado de la alarma de negocio | Verde / rojo en vivo |
| Eventos de advertencia y error por tipo | Tabla de logs agrupada por servicio y mensaje |
| Advertencias y errores en el tiempo, por plataforma | Serie temporal por plataforma |
| CPU de la instancia EC2 app (%) | Contexto de infraestructura |

<img src="evidencias/capturas/cloudwatch/cloudwatch-21.png" width="900" alt="Dashboard unificado de CloudWatch durante la ejecución 1">

*Dashboard unificado durante la ejecución 1 (ventana 00:40–01:35 UTC).*

Lo que los logs revelan en cada ejecución (tabla del dashboard):

| Servicio | Mensaje | Ejecución 1 | Ejecución 2 (captura parcial) |
|---|---|---:|---:|
| `agenda` | agendamiento descartado sin persistir | **728** | **191** |
| `crm` | oportunidad creada sin cliente asociado | **685** | — |
| `gateway` | el proveedor externo devolvió un error | 5 | 4 |
| `agenda`, `gateway`, `crm`, `stock`, `pagos` | escenario de falla modificado | 8 / 8 / 8 / 6 / 4 | 5 / 4 / 4 / 4 / 2 |
| `stock` | error inesperado en el pool de conexiones | — | 1 |

La captura de la ejecución 2 se tomó ~1 minuto después de que sonara la alarma, por eso sus conteos son menores (ver [§4.8](#48-la-simulación-una-prueba-dos-ejecuciones-dos-zonas-horarias)).

### 4.4 Alarmas y notificaciones

**Alarma** `andys-agendamientos-descartados` (CloudWatch):

| Parámetro | Valor |
|---|---|
| Namespace / métrica | `AndysMotors` / `AgendamientosDescartados` (personalizada, derivada de los logs de `agenda`) |
| Estadística y período | Suma, 1 minuto |
| Condición | `>= 1` en 1 de 1 puntos de datos |
| Datos faltantes | Tratados como correctos (evita falsas alarmas en reposo) |
| Acción | Notificar al tópico SNS `andysmotors-alertas` → suscripción por correo (estado: **Confirmada**) |

**Evidencia de la cadena completa** (métrica → alarma → SNS → correo):

| Paso | Evidencia |
|---|---|
| Suscripción SNS confirmada | [`cloudwatch-08`](evidencias/capturas/cloudwatch/cloudwatch-08.png) |
| Alarma pasa a «En modo alarma» | [`cloudwatch-16`](evidencias/capturas/cloudwatch/cloudwatch-16.png), [`cloudwatch-17`](evidencias/capturas/cloudwatch/cloudwatch-17.png) |
| **Correo recibido** de AWS Notifications (01:21:50 UTC) | [`cloudwatch-15`](evidencias/capturas/cloudwatch/cloudwatch-15.png) |
| Historial con la acción SNS ejecutada | [`cloudwatch-11`](evidencias/capturas/cloudwatch/cloudwatch-11.png) |
| Alarma vuelve a «Correcto» tras el rollback | [`cloudwatch-20`](evidencias/capturas/cloudwatch/cloudwatch-20.png) |

<img src="evidencias/capturas/cloudwatch/cloudwatch-15.png" width="760" alt="Correo de AWS Notifications con la alarma en estado ALARM">

*El correo automático recibido: «OK → ALARM», con la razón «Threshold Crossed: 29.0 ≥ 1.0» (29 agendamientos descartados en el minuto evaluado).*

**Historial de la alarma** ([`cloudwatch-11`](evidencias/capturas/cloudwatch/cloudwatch-11.png), horas UTC):

| Fecha y hora (UTC) | Cambio | Acción SNS |
|---|---|---|
| 2026‑12‑06 23:54:15 | Alarma creada | — |
| 2026‑12‑06 23:55:36 | Datos insuficientes → Correcto | — |
| 2026‑12‑08 **01:21:50** | Correcto → **En alarma** (ejecución 1) | Ejecutada correctamente |
| 2026‑12‑08 01:33:50 | En alarma → Correcto | — |
| 2026‑12‑08 **18:18:50** | Correcto → **En alarma** (ejecución 2) | Ejecutada correctamente |
| 2026‑12‑08 18:42:50 | En alarma → Correcto | — |

**Resultado: tiempo de detección.** Cruzando el historial con la bitácora del simulador:

| | Ejecución 1 (×24) | Ejecución 2 (×12) |
|---|---:|---:|
| Falla `agenda_silenciosa` activada (UTC) | 01:20:09 | 18:17:36 |
| Alarma + correo (UTC) | 01:21:50 | 18:18:50 |
| **Detección automática (tiempo real)** | **1 min 41 s** | **1 min 14 s** |
| Detección manual en el incidente (13:20, hora del incidente) | 01:27:59 UTC | 18:33:16 UTC |
| Alarma anticipa a la detección manual | **6 min 9 s reales** | **14 min 26 s reales** |
| Equivalente en tiempo del incidente | ≈ **2 h 28 min** antes | ≈ **2 h 53 min** antes |

> *Cómo se calculó la última fila:* el simulador comprime el tiempo (×24 y ×12 respectivamente), de modo que 1 minuto real equivale a 24 (o 12) minutos de incidente. La alarma habría sonado hacia las 10:52 (ejecución 1) o 10:27 (ejecución 2) en hora del incidente, frente a la detección manual de las 13:20.

### 4.5 Umbrales de alerta

Los umbrales se derivan de los acuerdos de nivel de servicio del negocio, no de valores arbitrarios:

| Señal | Umbral | Fundamento | Dónde se aplica |
|---|---|---|---|
| `AgendamientosDescartados` | **≥ 1 por minuto** | Tolerancia a fallos **cero**: una visita confirmada y no guardada es una venta perdida, y el rubro depende de la agenda. Período de 1 min para detección rápida; datos faltantes como correctos para no alarmar en reposo. | Alarma de CloudWatch |
| Latencia p95 por plataforma | **SLO 2 s / SLA 3 s** | Dos niveles: advertencia al incumplir el objetivo interno (SLO) y rojo al acercarse al compromiso con el cliente (SLA). | Panel de latencia (línea y zona roja) |
| Pagos rechazados o con error | **Normal 4 %** | Tasa normal de rechazo según los parámetros del negocio; amarillo sobre lo normal y rojo con tasas mayores (4,6 % amarillo, 7,5 % amarillo, 17,3 % rojo en las capturas). | Panel de pagos |
| Agendamientos que sí quedan guardados | **Meta: SLO 99 %** (SLA 98 %); rojo bajo la meta | Indicador directo del SLI de negocio del post-mortem; en el incidente cayó a 0,0 %. | Panel de agenda |
| Disponibilidad técnica (no‑5xx) | **SLO 99,5 %** (SLA 99,0 %) | Mide la salud técnica; sirve de **contraste** con el SLI de negocio (ver [§2.4](#24-por-qué-nadie-lo-vio-la-ceguera-técnica)). | Panel de disponibilidad |

### 4.6 Estrategia FinOps

#### a) Taxonomía de etiquetas (tags)

Los recursos desplegados con Terraform llevan un mismo esquema de etiquetas:

| Clave | Valor (ejemplo) | Para qué sirve |
|---|---|---|
| `Proyecto` | `andys-motors` | Agrupar todo el gasto del caso |
| `Asignatura` | `ADY1103` | Imputar a la asignatura |
| `Entorno` | `eft` | Separar de otros entornos |
| `Responsable` | `val-ochoa` | Atribuir responsabilidad |
| `CentroCosto` | `observabilidad` | Centro de costo para reportes |
| `Gestionado` | `Terraform` | Indica que el recurso es infraestructura como código |
| `Name`, `Rol`, `Perfiles` | `andys-motors-app`, `aplicacion`, … | Identificar y clasificar cada instancia |

**Cobertura verificada:** la auditoría `aws ec2 describe-tags --filters "Name=tag:Proyecto,Values=andys-motors"` ([`tags_recursos.txt`](evidencias/capturas/tags_recursos.txt)) devuelve **26 recursos etiquetados**: 2 instancias, 2 volúmenes, 3 grupos de seguridad y 19 reglas de grupos de seguridad. El tópico SNS de alertas también se etiquetó con las cinco etiquetas principales (`Proyecto`, `Asignatura`, `Entorno`, `Responsable`, `CentroCosto`).

<img src="evidencias/capturas/cloudwatch/cloudwatch-10.png" width="620" alt="Etiquetas de la instancia andys-motors-app">

*Etiquetas de la instancia `andys-motors-app`. Más evidencias: [`cloudwatch-09`](evidencias/capturas/cloudwatch/cloudwatch-09.png) (borde), [`finops-06`](evidencias/capturas/finops/finops-06.png), [`finops-07`](evidencias/capturas/finops/finops-07.png), [`finops-08`](evidencias/capturas/finops/finops-08.png) (grupos de seguridad) y [`finops-09`](evidencias/capturas/finops/finops-09.png) (SNS).*

#### b) Gasto real observado

| Vista de Cost Explorer | Total | Promedio diario | Evidencia |
|---|---:|---:|---|
| Cuenta completa, 4–9 dic (16 servicios) | 9,75 US$ | 1,08 US$ | [`finops-01`](evidencias/capturas/finops/finops-01.png) |
| EC2‑Instancias, EC2‑Otros y CloudWatch, 6–9 dic | **0,94 US$** | 0,24 US$ | [`finops-02`](evidencias/capturas/finops/finops-02.png) |
| Los mismos 3 servicios, 4–9 dic | 4,80 US$ | 0,53 US$ | [`finops-05`](evidencias/capturas/finops/finops-05.png) |

El pico del 5 de diciembre es anterior al despliegue de AndysMotors (6 de diciembre): en la vista de cuenta completa aparecen servicios que este proyecto no usa (EKS, RDS, Elastic Load Balancing y API Gateway), que corresponden a laboratorios anteriores de la misma cuenta.

#### c) Presupuesto

Se creó el presupuesto de costos mensual `budget-observabilidad-andysmotors` por **10 US$** ([`finops-03`](evidencias/capturas/finops/finops-03.png)). A la fecha de la captura la cuenta había gastado 9,75 US$ (**97,45 %**) y el pronóstico del mes era 24,92 US$ (249 %), por lo que el umbral quedó superado. Este presupuesto mide **toda la cuenta** del Learner Lab, no solo este proyecto.

> **Limitación:** el Learner Lab no permite enviar el correo de verificación de las alertas de presupuesto (`notifications-contacts:CreateEmailContact`), por lo que esa notificación quedó «Inactive». La alarma operativa de CloudWatch, que sí usa SNS, funciona y está evidenciada en [§4.4](#44-alarmas-y-notificaciones).

#### d) Proyección financiera y relación costo‑beneficio

Costo mensual estimado de **mantener** la plataforma de observabilidad y el entorno, con AWS Pricing Calculator ([`finops-04`](evidencias/capturas/finops/finops-04.png)):

| Servicio | USD / mes |
|---|---:|
| Amazon EC2 (servidores borde y app) | 63,94 |
| Amazon VPC (IP públicas) | 7,30 |
| Amazon CloudWatch (observabilidad) | 1,20 |
| Amazon SNS (alertas por correo) | 0,00 |
| **Total mensual** | **72,44** |
| **Total 12 meses** | **869,28** |

Convertido a pesos con el tipo de cambio de referencia del post-mortem (**950 CLP/US$**): **68.818 CLP al mes** y **825.816 CLP al año**.

| Comparación con el post-mortem | Valor |
|---|---:|
| Pérdida real del incidente INC‑2026‑1114 | **154.843.440 CLP** |
| Costo anual de observabilidad (supuesto conservador: *todo* el entorno) | 825.816 CLP |
| **Pérdida del incidente por cada peso invertido en un año** | **≈ 188 veces** |
| Pérdida promedio por minuto de falla (154.843.440 ÷ 278 min, de 10:12 a 14:50) | ≈ 557.000 CLP/min |
| **Costo anual de observabilidad expresado en minutos de incidente** | **≈ 1,5 minutos** |

El supuesto es **deliberadamente conservador**: se atribuye a observabilidad el costo de las dos instancias completas, aunque esas instancias también sirven la aplicación. Aun así, un solo incidente como este cuesta casi 188 veces lo que cuesta un año de plataforma.

**Valor de la detección temprana.** Con la alarma, la falla se habría detectado ~2 h 28 min a 2 h 53 min antes (§4.4), es decir, entre el 53 % y el 62 % de los 278 minutos de exposición. Si la pérdida se distribuyera linealmente (supuesto simplificador), eso equivale a **~82 a ~96 millones de CLP evitables**.

El panel «Costos y Pérdidas» de Grafana muestra esta misma comparación en vivo. Sus valores iniciales (25.000 CLP/mes, 300.000 CLP/año, 516 veces) eran **provisionales** y se reemplazaron por los del Pricing Calculator:

<img src="evidencias/capturas/grafana/grafana-25.png" width="760" alt="Dashboard de costos con los valores del Pricing Calculator: 68.818 CLP mensuales, 825.816 CLP anuales y 188 veces">

*Versión final: costo mensual 68.818 CLP, costo anual 825.816 CLP, relación 188 veces. La versión provisional aparece en [`grafana-09`](evidencias/capturas/grafana/grafana-09.png) y [`grafana-20`](evidencias/capturas/grafana/grafana-20.png).*

#### e) Optimizaciones propuestas

1. **Ajustar el tamaño de las instancias.** El EC2 pesa ~88 % del costo estimado (63,94 de 72,44 US$). Durante el incidente la CPU llegó a 14,5 % y la RAM a ~32 %, así que existe holgura para evaluar un tamaño menor, a validar con una prueba de carga.
2. **Apagar fuera de horario** el entorno no productivo (la alarma y los logs no necesitan el servidor de laboratorio encendido todo el mes).
3. **Presupuesto filtrado por la etiqueta `Proyecto`**, para separar el gasto de AndysMotors del resto de la cuenta (requiere activar las etiquetas de asignación de costos, no disponible en el Learner Lab).
4. **Retención de logs en 7 días** (ya aplicada) para acotar el costo de almacenamiento en CloudWatch.

### 4.7 Dashboards y evidencias dinámicas

Se construyeron **tres dashboards en Grafana**, organizados en carpeta con etiquetas (`andysmotors`, `eft`, `infraestructura` / `negocio` / `costos`) — [`grafana-13`](evidencias/capturas/grafana/grafana-13.png). Todos cumplen los requisitos mínimos: más de 3 paneles con distintos tipos de visualización, títulos claros con unidad, ejes etiquetados y semaforización por umbral.

| Dashboard | Audiencia y lenguaje | Paneles (tipo) |
|---|---|---|
| **Andys Motors – Infraestructura** | Operaciones / TI · jerga técnica | CPU EC2 (medidor) · RAM (medidor) · Disponibilidad no‑5xx (estadística, SLO) · Targets de Prometheus activos de 9 (estadística) · Latencia p95 por plataforma (serie temporal, SLO 2 s / SLA 3 s) · Latencia p95 de dependencias: BD y proveedor de pagos (serie temporal) · Errores 5xx por plataforma (barras) |
| **Andys Motors – Negocio** | Negocio y gerencia · lenguaje de negocio | Agendamientos que sí quedan guardados % · Clientes con agenda confirmada que no quedó guardada · Pagos rechazados o con error % (normal 4 %) · Dinero cobrado por minuto en CLP (estadística con gráfico) · Agendamientos por minuto: pedidos vs. guardados (serie temporal) · Oportunidades por minuto: creadas vs. asignadas (serie temporal) · Resultado de los pagos (anillo) |
| **Andys Motors – Costos y Pérdidas** | Gerencia · lenguaje ejecutivo, en pesos chilenos | Pérdida por visitas no guardadas · Pérdida por oportunidades sin cliente · Pérdida por pagos fallidos · **Pérdida total estimada** (estadísticas) · Pérdida estimada en el tiempo (serie temporal) · Inversión vs. pérdida (barras) · Costo mensual estimado · **Pérdida por cada peso invertido (veces)** |

#### Evidencia dinámica (video)

El comportamiento en vivo de los tres dashboards durante el incidente simulado (Infraestructura, Negocio y Costos y Pérdidas reaccionando a cada falla) está grabado en video (por su peso, 145 MB, no se incluye en el repositorio): **[Ver video en Google Drive](https://drive.google.com/file/d/16OCQM0Nm9mGooDk8a9ErfRLidHtSbvzx/view?usp=sharing)**.

#### Evidencias estáticas: el mismo incidente, tres miradas

Mismo momento de la ejecución 1, tres dashboards. La infraestructura (primera imagen) se ve casi normal; el negocio y los costos muestran el daño:

<img src="evidencias/capturas/grafana/grafana-26.png" width="760" alt="Dashboard de infraestructura en el pico del incidente">

*Infraestructura (ventana 22:15–22:35, hora Chile): la latencia p95 sube, pero la disponibilidad se mantiene en 100 % y la CPU, en un 6 %.*

<img src="evidencias/capturas/grafana/grafana-27.png" width="760" alt="Dashboard de negocio en el pico del incidente">

*Negocio (misma ventana): solo 37,9 % de los agendamientos se guardan, 740 clientes con agenda confirmada que no quedó guardada y 7,5 % de pagos rechazados.*

<img src="evidencias/capturas/grafana/grafana-18.png" width="760" alt="Dashboard de negocio con 0 % de agendamientos guardados">

*Negocio un poco más tarde: 0,0 % de agendamientos guardados, 470 clientes afectados y 17,3 % de pagos con problemas.*

### 4.8 La simulación: una prueba, dos ejecuciones, dos zonas horarias

La evidencia proviene de **una misma simulación (el incidente INC‑2026‑1114) ejecutada dos veces**, con el mismo script y los mismos escenarios. Se repitió porque en la primera ejecución faltaron capturas, y la segunda se usó para completar el material (por ejemplo, el historial de la alarma con la acción SNS).

| | Ejecución 1 | Ejecución 2 |
|---|---|---|
| Velocidad del simulador | ×24 (1 min real = 24 min de incidente) | ×12 (1 min real = 12 min de incidente) |
| Duración real | ~15 min | ~31 min |
| Inicio (UTC) | 8‑dic‑2026 **01:17** | 8‑dic‑2026 **18:11** |
| Inicio (hora de Chile, UTC−3) | 7‑dic‑2026 **22:17** | 8‑dic‑2026 **15:11** |
| Alarma (UTC) | 01:21:50 | 18:18:50 |
| Archivos | `…20261208-011708.*` | `…20261208-181136.*` |

**Por qué se ven horas distintas en las capturas:**

1. **Son dos ejecuciones**, a horas distintas (arriba).
2. **Cada herramienta muestra una zona horaria diferente:**

| Fuente | Zona horaria | Ejemplo (inicio de la ejecución 1) |
|---|---|---|
| CloudWatch (dashboard, alarmas, historial) | **UTC** | 01:20 |
| Prometheus UI | **UTC** | 01:17 |
| Bitácora y logs del simulador (`evidencias/simulacion/`) | **UTC** (la columna `hora_real_local` registra la hora de la EC2, que está en UTC) | 01:17:09 |
| **Grafana y el correo de AWS** (en el navegador) | **Hora de Chile (UTC−3)** | **22:17** (7‑dic) |

Por ejemplo, el correo de la alarma dice «01:21:50 UTC» en su cuerpo y se ve recibido a las **22:21** en la bandeja, y la misma alarma aparece a las 01:21:50 en CloudWatch. Es el mismo evento, visto en dos zonas horarias.

**Dónde está cada cosa:**

| Material | Ejecución 1 | Ejecución 2 |
|---|---|---|
| Lanzamiento del simulador | [`cloudwatch-14`](evidencias/capturas/cloudwatch/cloudwatch-14.png), [`18`](evidencias/capturas/cloudwatch/cloudwatch-18.png), [`19`](evidencias/capturas/cloudwatch/cloudwatch-19.png) | — |
| Dashboards de Grafana en el incidente | `grafana-14` a `grafana-20`, `grafana-26`, `grafana-27` | `grafana-23`, `grafana-24` (estado tras el cierre) |
| Dashboard unificado de CloudWatch | [`cloudwatch-21`](evidencias/capturas/cloudwatch/cloudwatch-21.png) | [`cloudwatch-22`](evidencias/capturas/cloudwatch/cloudwatch-22.png) |
| Alarma y correo | [`cloudwatch-15`](evidencias/capturas/cloudwatch/cloudwatch-15.png), [`16`](evidencias/capturas/cloudwatch/cloudwatch-16.png), [`17`](evidencias/capturas/cloudwatch/cloudwatch-17.png), [`20`](evidencias/capturas/cloudwatch/cloudwatch-20.png) | [`cloudwatch-11`](evidencias/capturas/cloudwatch/cloudwatch-11.png) (historial) |
| Logs y bitácora | `evidencias/simulacion/*20261208-011708*` | `evidencias/simulacion/*20261208-181136*` |

### 4.9 Estructura del repositorio y reproducción

```text
EFT-ADY1103-AndysMotors/
├── README.md                          ← este informe
├── cloudwatch/
│   └── amazon-cloudwatch-agent.json   ← agente: 6 logs → /andysmotors/plataformas
├── monitoreo/
│   ├── docker-compose.yml             ← Prometheus + Grafana + node_exporter
│   ├── prometheus.yml                 ← 9 targets, scrape 15 s
│   └── consultas_promql.txt           ← las 4 consultas PromQL
└── evidencias/
    ├── simulacion/                    ← bitácora y logs de tráfico (ejecuciones 1 y 2)
    ├── capturas/
    │   ├── cloudwatch/                ← logs, alarma, SNS, dashboard unificado
    │   ├── grafana/                   ← Prometheus, PromQL, 3 dashboards
    │   ├── finops/                    ← Cost Explorer, presupuesto, calculadora, tags
    │   └── tags_recursos.txt          ← auditoría de etiquetas (AWS CLI)
```

**Pasos para reproducir** (sobre la EC2 `app` desplegada con Terraform):

0. Desplegar la infraestructura (instancias `borde` y `app`) con el código Terraform del repositorio de la asignatura: <https://github.com/asanchezo-duoc/ADY1103-Activities>. Los archivos de estado y variables (`*.tfstate`, `*.tfvars`) no se versionan en este repositorio por contener datos del entorno.
1. Copiar `monitoreo/` a la EC2 y crear `.env` con `GRAFANA_PASSWORD=<clave>` (no se versiona).
2. Levantar el stack: `sudo docker compose up -d` (en `monitoreo/`). Verificar con `sudo docker compose ps`.
3. Instalar el CloudWatch Agent y cargar `cloudwatch/amazon-cloudwatch-agent.json` con `amazon-cloudwatch-agent-ctl` (`fetch-config`).
4. Crear en CloudWatch la métrica `AgendamientosDescartados`, la alarma y el tópico SNS `andysmotors-alertas` con su suscripción por correo.
5. En Grafana, agregar el origen de datos Prometheus (`http://localhost:9090`) y construir los 3 dashboards.
6. Lanzar el incidente con el simulador del docente, por ejemplo: `nohup python3 scripts/simular_incidente.py --velocidad 24 --url http://<IP-borde> --salida ~/evidencias > ~/sim.log 2>&1 &`.

---

## 5. Conclusiones

**1. El incidente fue un problema de visibilidad, no de capacidad.** Durante 3 h 08 min el sistema estuvo «sano» según la infraestructura (CPU de EC2 bajo 46 %, *health checks* en 200 y todos los *backends* en verde) mientras la agenda perdía visitas. El único detector fue un cliente en la sucursal de Maipú.

**2. La observabilidad implementada habría cambiado el desenlace.** La alarma de negocio se disparó **1 min 14 s – 1 min 41 s** después de activada la falla, y el correo llegó de inmediato. En la escala de tiempo del incidente, eso es **~2,5 a ~3 horas antes** que la detección manual. Con una pérdida promedio de ~557.000 CLP por minuto, la detección temprana protege del orden de **80 a 96 millones de CLP**, bajo un supuesto de pérdida lineal.

**3. Ningún tipo de monitoreo basta por sí solo.** La infraestructura (Prometheus) mostró la presión sobre `gateway` y `pagos`; el negocio (métricas propias de agenda y CRM) reveló la falla silenciosa; los logs (CloudWatch) la confirmaron con 728 eventos concretos; y los costos tradujeron todo a pesos. La combinación permite distinguir **qué** falló, **dónde** y **cuánto cuesta**.

**4. La inversión se justifica con holgura.** Atribuyéndole a la observabilidad el costo completo del entorno (825.816 CLP al año), un solo incidente como el de INC‑2026‑1114 cuesta **~188 veces más**. La plataforma se paga con unos 1,5 minutos de falla evitada.

**5. Limitaciones y trabajo futuro**
- **Alertas de Prometheus:** hoy el único disparador automático es la alarma de CloudWatch. Falta agregar reglas de alerta (por ejemplo, p95 > SLA de 3 s durante 2 minutos) con Alertmanager, para cubrir también las fallas técnicas de `gateway` y `pagos`.
- **Presupuesto:** el correo de verificación del presupuesto no pudo activarse por permisos del Learner Lab, y el presupuesto abarca toda la cuenta; en un entorno real se filtraría por la etiqueta `Proyecto`.
- **Dashboards como código:** exportar los JSON de Grafana y el dashboard de CloudWatch al repositorio permitiría reproducirlos sin pasos manuales.
- **Optimización de costos:** evaluar tamaños de instancia menores y apagado programado (§4.6‑e).

---

## Anexo: mapa de evidencias

**CloudWatch** — `evidencias/capturas/cloudwatch/`

| Archivo | Qué muestra |
|---|---|
| `cloudwatch-01` | SSH a la EC2 app, 7 contenedores `healthy`, logs en `/var/log/andysmotors`, métricas de agenda |
| `cloudwatch-02`, `03`, `04` | Despliegue del stack de monitoreo: `docker compose up -d`, copia por `scp` y estado de los servicios |
| `cloudwatch-05`, `06` | Instalación y estado `running` del CloudWatch Agent |
| `cloudwatch-07`, `25` | Grupo de logs `/andysmotors/plataformas` y sus 6 flujos |
| `cloudwatch-08` | Suscripción SNS confirmada |
| `cloudwatch-09`, `10` | Etiquetas de las instancias borde y app |
| `cloudwatch-11`, `12` | Historial y configuración de la alarma |
| `cloudwatch-13`, `21`, `22`, `23`, `24` | Dashboard unificado (antes, durante y vista ampliada) y lista de paneles |
| `cloudwatch-14`, `18`, `19` | Lanzamiento y plan del simulador; cierre de escenarios |
| `cloudwatch-15`, `16`, `17`, `20` | Correo, gráfico y estado de la alarma |

**Grafana y Prometheus** — `evidencias/capturas/grafana/`

| Archivo | Qué muestra |
|---|---|
| `grafana-01` a `05` | Targets (9 UP), `sum(up)`, CPU, RAM y p95 en Prometheus |
| `grafana-06`, `07` | Origen de datos Prometheus en Grafana, consulta exitosa |
| `grafana-08`, `09`, `10`, `22`, `23`, `24` | Los tres dashboards en reposo |
| `grafana-11`, `12`, `14`, `15`, `21` | Consultas PromQL en gráfico (reposo e incidente) |
| `grafana-13` | Carpeta con los tres dashboards y sus etiquetas |
| `grafana-16`, `17`, `18`, `19`, `20`, `26`, `27` | Los dashboards durante el incidente (ejecución 1) |
| `grafana-25` | Dashboard de costos con los valores finales del Pricing Calculator |

**FinOps** — `evidencias/capturas/finops/`

| Archivo | Qué muestra |
|---|---|
| `finops-01`, `02`, `05` | Cost Explorer (cuenta, proyecto y ventana ampliada) |
| `finops-03` | Presupuesto mensual |
| `finops-04` | AWS Pricing Calculator |
| `finops-06`, `07`, `08`, `09` | Etiquetas de los grupos de seguridad y del tópico SNS |
