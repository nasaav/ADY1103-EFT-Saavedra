# Tecnología a tu Medida | Evaluación Final Transversal

**Estudiante:** Nathaly Saavedra Aranguiz  
**Asignatura:** ADY1103 — Monitoreo y Observabilidad · Duoc UC  
**Rubro:** 4 — Ecommerce | **Fecha:** 8 de diciembre de 2026

## Declaración de uso de inteligencia artificial

Se utilizó ChatGPT (OpenAI) para orientación técnica, apoyo en consultas y configuración, organización de evidencias, redacción del informe y preparación de la defensa. Prompts representativos: «el informe de justificación, despues armamos la estructura para github», «que más nos falta para terminar mi examen» y «si por favor» (continuación de la solicitud de elaborar el README) y «hazme el readme con las evidencias». Los resultados de laboratorio corresponden a la implementación realizada por la estudiante.

## 1. Introducción

Tecnología a tu Medida es una empresa ficticia de comercio electrónico de productos tecnológicos. Su continuidad depende de que los clientes puedan consultar productos y completar transacciones sin errores ni demoras excesivas. Una interrupción del servicio afecta directamente las ventas y la confianza del cliente.

Esta evaluación integra monitoreo de infraestructura, rendimiento transaccional, registros y costos mediante Prometheus, Grafana y servicios AWS. El propósito es pasar de una operación reactiva a una detección basada en señales medibles.

## 2. Planteamiento del problema

El post-mortem de referencia describe un incidente de nivel 1 causado por reintentos ilimitados hacia un proveedor externo con resolución DNS lenta. La acumulación de descriptores de archivo e hilos agotó recursos del proceso y provocó errores HTTP 5xx y demoras. Los clientes detectaron la falla antes que soporte.

| Acuerdo o indicador | Objetivo de referencia | Impacto |
|---|---|---|
| SLA disponibilidad mensual | 99 % | Consumo del presupuesto de error; no se acredita incumplimiento mensual completo |
| SLO errores HTTP 5xx | ≤ 1 % por minuto | 35,2 % observado en la simulación |
| SLO latencia p95 | ≤ 1 segundo | Aproximadamente 4,5 segundos observados |

La disponibilidad sin 5xx es un SLI aproximado de éxito HTTP, no una medición mensual completa del SLA. La secuencia DNS → acumulación de recursos → degradación transaccional permite orientar el diagnóstico hacia la causa y no solo hacia sus síntomas.

## 3. Objetivos de observabilidad

- Detectar aumentos de latencia DNS, hilos y descriptores antes de que se agrave el impacto comercial.
- Medir errores, latencia y transacciones mediante indicadores comprensibles para soporte y gerencia.
- Centralizar registros y convertir eventos relevantes en métricas y notificaciones automáticas.
- Relacionar la exposición económica del negocio con el costo de la solución de observabilidad.
- Validar la detección y recuperación mediante una simulación reproducible y evidencias visuales.

## 4. Desarrollo de la solución

### 4.1 Arquitectura e instrumentación

Se utilizó una instancia EC2 t3.small con volumen gp3 de 20 GiB en us-east-1. Docker Compose permite desplegar Prometheus y Grafana. El simulador actúa como exporter de métricas del proceso; CloudWatch complementa la observabilidad de la instancia y los registros.

```mermaid
flowchart LR
    S[Simulador Ecommerce] --> P[Prometheus]
    P --> G[Grafana]
    S --> L[Logs transaccionales]
    L --> A[CloudWatch Agent]
    A --> C[CloudWatch Logs]
    C --> F[Filtro métrico]
    F --> M[CloudWatch Alarm]
    M --> N[Amazon SNS]
    N --> E[Correo soporte TI]
    I[Inyector FinOps] --> W[CloudWatch métricas]
    W --> G
    EC[EC2 y agente] --> W
```

Prometheus utiliza en la configuración base un intervalo de recolección y evaluación de 15 segundos, con jobs `prometheus` y `simulador_negocio`. El simulador expone `/metrics` en el puerto 8000. La configuración definitiva y sus comentarios deben conservarse en el repositorio. El archivo docker-compose.yml configura una retención de 15 días y volúmenes persistentes; el agente configura retención de logs de 7 días.

#### Evidencias visuales

![Instancia EC2 del laboratorio](Evidencias/ec2/01_instancia_ec2.png)

*Figura 1. Instancia EC2 del laboratorio.*

![Configuración de seguridad de red](Evidencias/ec2/02_security_group.png)

*Figura 2. Configuración de seguridad de red.*

![Despliegue de los contenedores](Evidencias/prometheus/01_contenedores_operativos.png)

*Figura 3. Despliegue de los contenedores.*

![Validación de la fuente Prometheus en Grafana](Evidencias/grafana/01_conexion_prometheus_exitosa.png)

*Figura 4. Validación de la fuente Prometheus en Grafana.*

![Estado operativo de los targets](Evidencias/prometheus/Prometheus_Targets_UP.png.png)

*Figura 5. Estado operativo de los targets.*

![Exposición de métricas del simulador](Evidencias/prometheus/03_metricas_simulador.png.png)

*Figura 6. Exposición de métricas del simulador.*

### 4.2 Dashboard de infraestructura

El dashboard técnico incluye CPU y memoria del proceso, descriptores abiertos, resolución DNS, hilos activos y tiempo activo. Estas métricas no deben confundirse con CPU o memoria de toda la instancia EC2.

| Indicador | Consulta PromQL | Utilidad |
|---|---|---|
| CPU del proceso | `process_cpu_usage_percent` | Carga del proceso |
| Memoria | `process_memory_usage_bytes` | Consumo de memoria |
| Descriptores | `process_fds_open` | Acumulación de recursos abiertos |
| DNS | `network_dns_resolution_ms` | Demora de resolución |
| Hilos | `process_threads` | Saturación por concurrencia y reintentos |
| Uptime | `process_uptime_seconds` | Continuidad del proceso |

Durante la prueba los hilos pasaron de 21 a 84 y retornaron a 22. El incremento simultáneo de DNS y descriptores aportó contexto para interpretar la degradación.

#### Evidencias visuales

![Evolución del ciclo del incidente](Evidencias/grafana/Dashboard_SRE_Ciclo_Completo.png.png)

*Figura 7. Evolución del ciclo del incidente.*

![Degradación durante el incidente](Evidencias/grafana/Dashboard_SRE_Durante_Incidente.png.webp)

*Figura 8. Degradación durante el incidente.*

![Recuperación del servicio](Evidencias/grafana/Dashboard_SRE_Recuperacion_Completa.png)

*Figura 9. Recuperación del servicio.*

### 4.3 Dashboard de negocio

Los paneles muestran errores 5xx, disponibilidad sin 5xx, latencia p95, transacciones por estado, peticiones por segundo y errores por endpoint. Se utilizan tasas sobre ventanas de un minuto y cuantiles del histograma para analizar el rendimiento.

```promql
100 * (sum(rate(http_requests_total{status_code=~"5.."}[1m])) or 0 * sum(rate(http_requests_total[1m]))) / sum(rate(http_requests_total[1m]))
```

```promql
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))
```

```promql
sum by (status) (increase(business_transactions_total[1m]))
```

Los objetivos de semaforización son errores ≤ 1 %, disponibilidad de referencia ≥ 99 % y p95 ≤ 1 s. El gauge de errores mostró 35,2 % en rojo. La latencia p95 se acercó a 4,5 s. Los colores y umbrales efectivos de todos los paneles deben cotejarse con los JSON exportados. Una regla Grafana Firing independiente no está acreditada en las evidencias revisadas.

#### Evidencias visuales

![Evidencia de transacciones del negocio; complementar con el video y el JSON del dashboard de negocio](Evidencias/prometheus/transacciones_negocio.png)

*Figura 10. Evidencia de transacciones del negocio; complementar con el video y el JSON del dashboard de negocio.*

### 4.4 Logs, alarma y notificación

CloudWatch Agent despacha registros del simulador hacia CloudWatch Logs. Un filtro métrico transforma los eventos de incidente en la métrica personalizada `EventosIncidente`, que permite evaluar una alarma sin supervisión humana permanente.

| Parámetro | Configuración / resultado |
|---|---|
| Alarma | `EFT-Ecommerce-Errores5xx-Critico` |
| Región | us-east-1 |
| Estadística y periodo | Sum, 1 minuto |
| Umbral | Mayor que 12 |
| Valor detectado | 84 |
| Cambio | OK → ALARM |
| Notificación | Amazon SNS, correo recibido |
| Fecha de activación | 08-12-2026, 17:37:05 UTC |
| Recuperación | Retorno a OK observado |

El valor de 84 corresponde a eventos contabilizados, no a un porcentaje de errores. La notificación acredita que el umbral se superó siete veces y que el mecanismo de aviso funcionó. Las figuras siguientes documentan la alarma, la notificación y la recuperación.

#### Evidencias visuales

![Estado del agente CloudWatch](Evidencias/cloudwatch/01_agente_operativo.png)

*Figura 11. Estado del agente CloudWatch.*

![Grupo de registros transaccionales](Evidencias/cloudwatch/02_grupo_registros_creado.png)

*Figura 12. Grupo de registros transaccionales.*

![Validación de la configuración del agente](Evidencias/cloudwatch/03_configuracion_agente_validada.png)

*Figura 13. Validación de la configuración del agente.*

![Filtro métrico para eventos del incidente](Evidencias/cloudwatch/04_filtro_metrico_creado.png)

*Figura 14. Filtro métrico para eventos del incidente.*

![Conexión de Grafana con CloudWatch](Evidencias/grafana/02_conexion_cloudwatch_exitosa.png)

*Figura 15. Conexión de Grafana con CloudWatch.*

![Configuración de la alarma](Evidencias/alarmas/03_alarma_cloudwatch_creada.png)

*Figura 16. Configuración de la alarma.*

![Activación de la alarma crítica](Evidencias/alarmas/Alarma_5xx_Activada.png.png)

*Figura 17. Activación de la alarma crítica.*

![Correo SNS: 84 eventos frente al umbral de 12](Evidencias/alarmas/Notificacion_SNS_Incidente.png.png)

*Figura 18. Correo SNS: 84 eventos frente al umbral de 12.*

![Retorno de la alarma al estado OK](Evidencias/alarmas/alarma_recuperada_ok.png)

*Figura 19. Retorno de la alarma al estado OK.*

### 4.5 FinOps: costos, pérdidas y etiquetado

El inyector genera telemetría histórica simulada por tiempo, servicio, región, rubro y ambiente. Esto permite analizar tendencias y atribución de costos sin confundirlas con facturación real de AWS.

Etiquetas aplicadas a EC2 y EBS:

| Clave | Valor |
|---|---|
| CostCenter | TI-Observabilidad |
| Environment | Development |
| Company | Tecnologia-a-tu-Medida |
| BusinessUnit | Ecommerce |
| Project | ADY1103-EFT |
| Owner | Observability |
| Name | Tecnologia-a-tu-Medida-EFT |

El impacto económico de referencia se calcula con la fila Ecommerce del post-mortem docente:

| Concepto | USD |
|---|---:|
| 1.100 transacciones × 55 | 60.500 |
| Penalidades SLA | 3.000 |
| Recuperación: 5 horas × 4 personas × 60 | 1.200 |
| **Total por incidente** | **64.700** |
| **Exposición anual: 3 incidentes** | **194.100** |

Estos montos no corresponden a transacciones efectivamente perdidas durante el laboratorio. El simulador reproduce la forma del incidente y el post-mortem proporciona los montos de referencia.

El costo teórico de observabilidad es USD 22,64 mensuales (USD 271,68 anuales), con tarifas referenciales aún no verificadas. El cálculo excluye IPv4 pública, transferencia e impuestos. Apagar el entorno de desarrollo fuera de horario cuando no se requiera cobertura continua podría ahorrar USD 11,52 mensuales de EC2. La medida no se recomienda para monitoreo productivo permanente.

La exposición anual supera ampliamente el costo teórico de monitoreo, aunque no implica un ahorro garantizado. Los reintentos podrían elevar consumo y registros; no se midió correlación temporal entre el incidente y la serie histórica de costos. Se propone una alarma diaria de `UnblendedCost` con presupuesto mensual dividido por 30; no se acredita su implementación en esta EFT. No se utiliza la alarma RDS de una evaluación anterior como evidencia.

#### Evidencias visuales

![Etiquetado de EC2 para atribución de costos](Evidencias/ec2/03_etiquetas_finops.png)

*Figura 20. Etiquetado de EC2 para atribución de costos.*

![Etiquetado del volumen EBS](Evidencias/ec2/Evidencia_FinOps_Tags_EBS.png)

*Figura 21. Etiquetado del volumen EBS.*

![Etiquetado de SNS](Evidencias/finops/03_etiquetado_sns.png)

*Figura 22. Etiquetado de SNS.*

![Inyección de telemetría financiera simulada](Evidencias/finops/01_inyeccion_telemetria_exitosa.png)

*Figura 23. Inyección de telemetría financiera simulada.*

![Resumen de telemetría histórica](Evidencias/finops/02_resumen_telemetria_costos.png)

*Figura 24. Resumen de telemetría histórica.*

![Distribución por ambiente](Evidencias/finops/Grafana_Costos_por_Ambiente.png)

*Figura 25. Distribución por ambiente.*

![Distribución por región](Evidencias/finops/Grafana_Costos_por_region.png)

*Figura 26. Distribución por región.*

![Distribución por servicio](Evidencias/finops/Grafana_Costos_por_Servicio_AWS.png)

*Figura 27. Distribución por servicio.*

![Vista integral FinOps](Evidencias/finops/Grafana_Finops_Dashboard_Completo.png)

*Figura 28. Vista integral FinOps.*

![Indicador de transacciones perdidas en la simulación](Evidencias/finops/grafana_transacciones_perdidas.png)

*Figura 29. Indicador de transacciones perdidas en la simulación.*

![Vista de costos y pérdidas](Evidencias/finops/Dashboard_FinOps_Costos_y_Perdidas.png)

*Figura 30. Vista de costos y pérdidas.*

### 4.6 Evidencias y archivos

- [Configuraciones](Configuraciones/): scripts y archivos del laboratorio.
- [Dashboards](Dashboards/): exportaciones JSON de infraestructura, negocio y FinOps.
- [Evidencias](Evidencias/): capturas de AWS, Prometheus, Grafana y alarmas.
- [Justificación de arquitectura y costos](justificacion-arquitectura.md): análisis detallado.
- [Video de demostración](Evidencias/Demo_EFT_Final_SNS.mp4): secuencia resumida de 4 min 52 s.

Las rutas de las figuras y del video corresponden al listado local de evidencias. Su disponibilidad en GitHub debe comprobarse después de actualizar el informe. La evidencia dinámica debe permitir identificar los tres dashboards y su comportamiento, además del dashboard CloudWatch y el correo SNS. Revisar que las capturas y el video no expongan credenciales ni información sensible.

### 4.7 Alcance de la validación

El video reúne la demostración del laboratorio. No se identifica en el listado una captura inequívoca del dashboard unificado de CloudWatch ni una captura estática independiente del dashboard de negocio completo. La regla Grafana en Firing y la alarma de costos de esta EFT no están acreditadas. No se presentan como implementaciones comprobadas.

## 5. Conclusiones

La solución permitió observar la degradación de recursos del proceso, relacionarla con errores y latencia del negocio y activar una notificación automática mediante CloudWatch y SNS. La recuperación observada permite comparar el comportamiento antes, durante y después del incidente.

Para Tecnología a tu Medida, la observabilidad constituye una inversión orientada a reducir el tiempo de detección y facilitar el diagnóstico. La prevención de recurrencias requiere además limitar reintentos, establecer tiempos de espera y evaluar mecanismos de aislamiento del proveedor externo. Estas medidas son recomendaciones, no cambios acreditados en la aplicación.

La proyección económica justifica evaluar la inversión sin atribuirle ahorros no medidos. En producción se deberá revisar redundancia, retención, seguridad, alertas y presupuesto de acuerdo con el volumen real y los objetivos de servicio.

## Referencias

- Pauta de evaluación EFT ADY1103, Duoc UC.
- `post-mortem-eft.md`, secciones 1–7.
- Guía paso a paso y plantilla de justificación de arquitectura EFT.
- Evidencias del laboratorio del 8 de diciembre de 2026.
- [AWS EC2 Pricing](https://aws.amazon.com/ec2/pricing/on-demand/), [EBS](https://aws.amazon.com/ebs/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) y [SNS](https://aws.amazon.com/sns/pricing/): referencias para validar tarifas.
