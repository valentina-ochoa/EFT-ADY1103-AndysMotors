# EFT ADY1103 – Monitoreo y Observabilidad: AndysMotors

**Asignatura:** ADY1103 Monitoreo y Observabilidad – DUOC UC
**Autora:** Valentina Ochoa
**Rol:** Consultora SRE

## Descripción del caso

AndysMotors es una empresa de venta presencial de vehículos nuevos y usados que opera con seis plataformas internas: web, stock, agenda, CRM, pagos y un gateway hacia el proveedor externo de pagos. Este repositorio reúne la implementación de observabilidad construida para la empresa durante la Evaluación Final Transversal: métricas con Prometheus y Grafana, logs centralizados con Amazon CloudWatch, alertamiento con SNS y gobierno de costos con etiquetas FinOps. Todo se validó con una simulación de incidente que reproduce una jornada de la "Feria de Usados Certificados".

## Arquitectura

La infraestructura se despliega en AWS con Terraform y está compuesta por dos instancias EC2. La instancia **app** ejecuta las seis plataformas del caso en contenedores, junto al stack de monitoreo (Prometheus, Grafana y node_exporter) y el CloudWatch Agent. La instancia **borde** ejecuta HAProxy, que Prometheus consulta por su IP privada.

Prometheus recolecta métricas cada 15 segundos desde 9 targets: él mismo, node_exporter (CPU, memoria, disco y red de la EC2), las 6 plataformas (métricas RED y de negocio en `/metrics`) y HAProxy. Grafana consume esas métricas en 3 dashboards. En paralelo, el CloudWatch Agent envía los 6 logs de las plataformas al grupo `/andysmotors/plataformas`, donde un filtro métrico convierte los agendamientos descartados en una métrica que dispara una alarma con notificación por correo vía SNS.

## Estructura del repositorio

```
├── cloudwatch/
│   └── amazon-cloudwatch-agent.json     Configuración del agente (6 logs, retención 7 días)
├── monitoreo/
│   ├── docker-compose.yml               Stack Prometheus + Grafana + node_exporter
│   └── prometheus.yml                   Configuración de scraping (9 targets)
├── evidencias/
│   ├── capturas/
│   │   ├── cloudwatch/                  Logs, Logs Insights, filtro métrico, alarma, SNS y dashboard
│   │   ├── grafana/                     Targets de Prometheus y los 3 dashboards de Grafana
│   │   ├── finops/                      Costos y etiquetado de recursos
│   │   └── tags_recursos.txt            Salida de la auditoría de etiquetas por AWS CLI
│   └── simulacion/                      Bitácoras y logs de tráfico de las dos corridas
└── .gitignore
```

## Infraestructura (Terraform)

La infraestructura se levantó con el Terraform del repositorio del docente, carpeta `Casos/AndysMotors/infra`: https://github.com/asanchezo-duoc/ADY1103-Activities

Por eso el código Terraform no se duplica en este repositorio; aquí se versiona únicamente lo construido sobre esa base.

## Monitoreo con Prometheus y Grafana

El stack corre con Docker Compose usando `network_mode: host`, de modo que los contenedores leen las plataformas en `localhost`. Prometheus conserva 7 días de datos (`--storage.tsdb.retention.time=7d`). La contraseña de administrador de Grafana no está en el repositorio: se lee desde la variable `GRAFANA_PASSWORD` definida en un archivo `.env` del servidor, excluido por `.gitignore`.

Prometheus queda disponible en el puerto 9090 y Grafana en el 3000.

## Logs y alertamiento con CloudWatch

El CloudWatch Agent envía los logs de `/var/log/andysmotors/*.log` al grupo `/andysmotors/plataformas`, con un stream por plataforma y retención de 7 días. Sobre ese grupo se configuró el filtro métrico `agendamientos-descartados` y la alarma `andys-agendamientos-descartados`, que notifica por correo mediante un tema SNS. Las vistas principales se reúnen en el dashboard `andys-motors-unificado`.

## FinOps y costos de la observabilidad

### Etiquetado de recursos

Los recursos del proyecto están etiquetados con la taxonomía `Proyecto`, `Asignatura`, `Entorno`, `Responsable` y `CentroCosto`. La auditoría de etiquetas realizada con AWS CLI está en `evidencias/capturas/tags_recursos.txt`. La cuenta de AWS Academy es compartida con otras asignaturas, por lo que los servicios que aparecen en Cost Explorer y no corresponden a esta arquitectura (por ejemplo EKS o RDS) pertenecen a otros proyectos; lo atribuible a AndysMotors es EC2 y CloudWatch.

### Estimación de costos en AWS Pricing Calculator

Para proyectar cuánto cuesta mantener esta solución en producción se armó una estimación en AWS Pricing Calculator, región Este de EE. UU. (Norte de Virginia), con los mismos componentes desplegados en el laboratorio. Amazon EC2 es el costo principal, con 63,94 USD al mes, y corresponde a las dos instancias del caso (borde y app) en tenencia compartida. Amazon VPC suma 7,30 USD al mes por las direcciones IPv4 públicas que AWS cobra desde 2024. Amazon CloudWatch, que concentra los logs, el filtro métrico, la alarma y el dashboard, cuesta solo 1,20 USD al mes. Amazon SNS queda en 0,00 USD, porque el volumen de alertas por correo (unas 1.000 solicitudes al mes) está dentro de la capa gratuita.

En total, la observabilidad de AndysMotors cuesta **72,44 USD al mes** y **869,28 USD al año**, sin costo inicial. Convertido a un tipo de cambio de referencia de 950 CLP por dólar, eso equivale a unos **68.818 CLP mensuales** y **825.816 CLP anuales**.

### Costo frente a la pérdida del incidente

La pérdida estimada en el post-mortem del incidente de la Feria de Usados Certificados fue de **154.843.440 CLP**. Esa cifra equivale a unas **187 veces el costo anual** de toda la plataforma de observabilidad. Dicho de otra forma, basta con que el monitoreo evite una fracción muy pequeña de un solo incidente como este para pagar varios años de operación. Lo que aporta valor no es solo detectar la falla, sino detectarla rápido: en la simulación, la alarma de CloudWatch avisó por correo de la falla de agenda en menos de dos minutos (ver la sección de tiempos de detección), mientras que en el escenario original del caso la falla se descubrió recién cuando una sucursal reclamó, más de tres horas después.

Gran parte del gasto está en las instancias EC2, no en las herramientas de observabilidad en sí, así que la principal palanca de ahorro sería ajustar el tamaño de las instancias o usar planes de ahorro. CloudWatch y SNS ya tienen un costo casi nulo.

Evidencia: captura del resumen de la estimación en `evidencias/capturas/finops/` y estimación exportada en `evidencias/`. Enlace a la estimación: <pega aquí el enlace del botón Compartir>

## Simulación del incidente

La simulación se ejecutó con el script del docente, que inyecta tráfico y activa escenarios de falla siguiendo la línea de tiempo de la jornada: `agenda_silenciosa` (la agenda responde 201 sin guardar), `db_lenta`, `gateway_lento`, `crm_huerfano` y `gateway_rechazos`, hasta el rollback y cierre del incidente.

Se realizaron **dos corridas** el 8 de diciembre de 2026, y ambas se conservan sin modificar en `evidencias/simulacion/`, identificadas por la fecha y hora en el nombre de cada archivo:

- **Corrida 1** (`20261208-011708`), con `--velocidad 24`, de 01:17:09 a 01:32:34 UTC. Sirvió como prueba completa y rápida del flujo.
- **Corrida 2** (`20261208-181136`), con `--velocidad 12`, de 18:11:36 a 18:42:26 UTC. Al ir a la mitad de velocidad, cada escenario dura el doble, lo que dio ventanas más amplias para que Prometheus, Grafana y CloudWatch registraran cada falla. El escenario `agenda_silenciosa` se activó a las 18:17:36 UTC.

Cada corrida tiene su bitácora del incidente (`bitacora_incidente_*.csv`) y sus logs de tráfico base y de campaña (`trafico_base_*.log` y `trafico_campana_*.log`).

### Tiempos de detección

Los tiempos se midieron sobre la corrida 1 y están en hora de Chile (UTC−3); por ejemplo, las 22:20:09 corresponden a las 01:20:09 UTC de la bitácora `20261208-011708`. El único tiempo medido con exactitud es el de `agenda_silenciosa`, porque la alarma y el correo SNS dejan registro de la hora. Los demás son lecturas de los gráficos de Grafana, con un margen aproximado de 30 segundos.

La falla `agenda_silenciosa` se activó a las 22:20:09 y la alarma de CloudWatch, con su correo SNS, la detectó a las 22:21:50, es decir, en **1 minuto y 41 segundos** (medido). En el dashboard se ve cómo la línea de agendamientos guardados empieza a caer pasadas las 22:20 y llega a cero cerca de las 22:22, mientras los pedidos siguen entre 60 y 70 por minuto. Las fallas `db_lenta` (activada a las 22:22:21) y `gateway_lento` (22:23:49) se vieron en el dashboard de Infraestructura en menos de 30 segundos (estimado). La falla `crm_huerfano` (22:25:04) se detectó en el dashboard de Negocio en unos 30 a 60 segundos (estimado), cuando las líneas de oportunidades creadas y asignadas, que iban juntas, se separan cerca de las 22:25.

La falla `gateway_rechazos` (22:25:54) quedó como **no medida**, porque el panel de pagos muestra un valor y no una serie en el tiempo, así que no permite leer la hora de detección. Su evidencia es el gráfico de dona, que muestra 149 pagos rechazados de 753, un 20% frente al 4% normal. En total, 4 de las 5 fallas tienen tiempo de detección medido o estimado.

## Cómo reproducir

1. Clonar el repositorio del docente y desplegar la infraestructura desde `Casos/AndysMotors/infra` con `terraform init` y `terraform apply`.
2. En la EC2 app, copiar la carpeta `monitoreo/`, crear un archivo `.env` con `GRAFANA_PASSWORD=<PASSWORD>` y ejecutar `sudo docker compose up -d`.
3. Copiar `cloudwatch/amazon-cloudwatch-agent.json` a la EC2 y cargarlo con:
   `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/ruta/amazon-cloudwatch-agent.json`
4. Ejecutar el script de simulación del docente y observar los dashboards y la alarma.

## Seguridad del repositorio

El repositorio es público, por lo que `.gitignore` excluye llaves `.pem`, archivos `.env`, estados y variables de Terraform (`*.tfstate`, `*.tfvars`, `.terraform/`) y credenciales de AWS.
