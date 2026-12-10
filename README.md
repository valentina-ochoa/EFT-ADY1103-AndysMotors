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

## FinOps

Los recursos del proyecto están etiquetados con la taxonomía `Proyecto`, `Asignatura`, `Entorno`, `Responsable` y `CentroCosto`. La auditoría de etiquetas realizada con AWS CLI está en `evidencias/capturas/tags_recursos.txt`. La cuenta de AWS Academy es compartida con otras asignaturas, por lo que los servicios que aparecen en Cost Explorer y no corresponden a esta arquitectura (por ejemplo EKS o RDS) pertenecen a otros proyectos; lo atribuible a AndysMotors es EC2 y CloudWatch.

## Simulación del incidente

La simulación se ejecutó con el script del docente, que inyecta tráfico y activa escenarios de falla siguiendo la línea de tiempo de la jornada: `agenda_silenciosa` (la agenda responde 201 sin guardar), `db_lenta`, `gateway_lento`, `crm_huerfano` y `gateway_rechazos`, hasta el rollback y cierre del incidente.

Se realizaron **dos corridas** el 8 de diciembre de 2026, y ambas se conservan sin modificar en `evidencias/simulacion/`, identificadas por la fecha y hora en el nombre de cada archivo:

- **Corrida 1** (`20261208-011708`), con `--velocidad 24`, de 01:17:09 a 01:32:34 UTC. Sirvió como prueba completa y rápida del flujo.
- **Corrida 2** (`20261208-181136`), con `--velocidad 12`, de 18:11:36 a 18:42:26 UTC. Al ir a la mitad de velocidad, cada escenario dura el doble, lo que dio ventanas más amplias para que Prometheus, Grafana y CloudWatch registraran cada falla. El escenario `agenda_silenciosa` se activó a las 18:17:36 UTC.

Cada corrida tiene su bitácora del incidente (`bitacora_incidente_*.csv`) y sus logs de tráfico base y de campaña (`trafico_base_*.log` y `trafico_campana_*.log`).

## Cómo reproducir

1. Clonar el repositorio del docente y desplegar la infraestructura desde `Casos/AndysMotors/infra` con `terraform init` y `terraform apply`.
2. En la EC2 app, copiar la carpeta `monitoreo/`, crear un archivo `.env` con `GRAFANA_PASSWORD=<contraseña>` y ejecutar `sudo docker compose up -d`.
3. Copiar `cloudwatch/amazon-cloudwatch-agent.json` a la EC2 y cargarlo con:
   `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/ruta/amazon-cloudwatch-agent.json`
4. Ejecutar el script de simulación del docente y observar los dashboards y la alarma.

## Seguridad del repositorio

El repositorio es público, por lo que `.gitignore` excluye llaves `.pem`, archivos `.env`, estados y variables de Terraform (`*.tfstate`, `*.tfvars`, `.terraform/`) y credenciales de AWS.
