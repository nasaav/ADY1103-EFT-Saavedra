# Justificación de arquitectura y costos

Evaluación Final Transversal

Monitoreo y Observabilidad · ADY1103

Tecnología a tu Medida | Rubro 4: Ecommerce

Nathaly Saavedra Aranguiz

Duoc UC · 8 de diciembre de 2026

## Declaración de uso de IA

Se utilizó ChatGPT (OpenAI) como apoyo para la orientación técnica, organización de evidencias y redacción de la justificación. Prompts representativos: «avancemos», «el informe de justificación, despues armamos la estructura para github». La implementación corresponde al laboratorio realizado por la estudiante.

## 1. Problema que la arquitectura debe resolver

El servicio transaccional sufrió un incidente de nivel 1 por reintentos ilimitados contra un proveedor externo con resolución DNS lenta. Se acumularon descriptores y hilos, elevando los errores 5xx al 35 % y la latencia. Se afectaron el SLA de disponibilidad mensual de 99 % y los SLO de errores ≤ 1 % por minuto y latencia p95 ≤ 1 s. La pérdida de referencia fue USD 64.700 por incidente.

La solución busca detectar las señales de infraestructura antes del deterioro comercial y notificar al soporte sin depender de reclamos de clientes.

## 2. Herramientas por función

| Función / herramienta | Indicador | Justificación |
| --- | --- | --- |
| EC2 t3.small, EBS gp3 20 GiB, Docker Compose | 1, 3, 4 | Entorno único de laboratorio para ejecutar el simulador y los contenedores. |
| CloudWatch Agent, EC2 y Prometheus | 1, 3, 4 | Métricas del sistema y del proceso; consultas PromQL para detectar DNS lento, hilos y descriptores. |
| Grafana | 13 | Tres vistas diferenciadas: infraestructura, negocio y FinOps. |
| CloudWatch Agent y Logs | 6, 14 | Centralización de registros transaccionales para diagnóstico. |
| Filtro métrico CloudWatch | 6, 7, 14 | Transforma eventos del incidente en una métrica evaluable. |
| CloudWatch Alarms y SNS | 7, 10 | Notificación automática al superar el umbral. |
| Inyector FinOps y CloudWatch | 9, 15, 16 | Telemetría histórica simulada de costos por servicio, región y ambiente. |
| Etiquetas EC2 y EBS | 8 | Atribución por ambiente, centro de costo, proyecto y negocio. |
| Alarma UnblendedCost propuesta | 9, 16 | Control diario de presupuesto; no se acredita una alarma nueva de esta EFT. |

## 3. Umbrales y trazabilidad

| Indicador | Objetivo / umbral | Justificación y estado |
| --- | --- | --- |
| Errores 5xx – CloudWatch | SLO ≤ 1 %; EventosIncidente > 12 en 1 minuto | Alarma EFT-Ecommerce-Errores5xx-Critico verificada en ALARM y retorno a OK; correo SNS recibido. El conteo no equivale directamente a un porcentaje. |
| Errores 5xx – Grafana | SLO ≤ 1 %; referencia propuesta > 1 % | Gauge observado en rojo al 35,2 %. No se acredita una regla de alerta Firing independiente. |
| Latencia p95 | SLO ≤ 1 s | La simulación mostró valores superiores a 4 s. |
| Costo diario – propuesta | USD 30/mes para EC2 de producción; USD 1/día | Ejemplo de umbral Sum de 86400 s sobre UnblendedCost. No se presenta como implementado. |

Flujo de métricas: simulador → Prometheus → Grafana. Flujo de eventos: registros del simulador → CloudWatch Agent → CloudWatch Logs → filtro métrico → alarma → SNS → correo. Flujo de costos: inyector FinOps → CloudWatch → Grafana.

Durante la demostración los hilos activos pasaron de 21 a 84 y retornaron a 22; también se observó el aumento de descriptores y latencia DNS. El dashboard de negocio mostró 35,2 % de errores y una latencia p95 cercana a 4,5 s. La recuperación fue visible en las métricas y en el retorno de la alarma a OK.

Etiquetas aplicadas a EC2 y EBS: CostCenter=TI-Observabilidad, Environment=Development, Company=Tecnologia-a-tu-Medida, BusinessUnit=Ecommerce, Project=ADY1103-EFT, Owner=Observability y Name=Tecnologia-a-tu-Medida-EFT.

## 4. Costos y relación costo-beneficio

Estimación teórica en USD para us-east-1, con tarifas referenciales no verificadas en tiempo real. Supuestos: Linux bajo demanda, 730 horas/mes, 20 GiB gp3, 5 GB de logs ingeridos y retenidos, 10 métricas personalizadas, 2 alarmas estándar y 100 correos SNS. Sin impuestos, capa gratuita, transferencia ni IPv4 pública.

| Componente | Cálculo mensual | USD |
| --- | --- | --- |
| EC2 t3.small | 730 × 0,0208 | 15,18 |
| EBS gp3 | 20 × 0,08 | 1,60 |
| Ingesta de logs | 5 × 0,50 | 2,50 |
| Retención de logs | 5 × 0,03 | 0,15 |
| Métricas personalizadas | 10 × 0,30 | 3,00 |
| Alarmas estándar | 2 × 0,10 | 0,20 |
| SNS correo | 100 × 0,00002 | 0,002 |
| Total estimado | Redondeado | 22,64 |

Fuentes de tarifas a validar: aws.amazon.com/ec2/pricing/on-demand/; aws.amazon.com/ebs/pricing/; aws.amazon.com/cloudwatch/pricing/; aws.amazon.com/sns/pricing/. Fecha de elaboración: 08-12-2026.

| Impacto del post-mortem | USD |
| --- | --- |
| 1.100 transacciones × USD 55 | 60.500 |
| Penalidades SLA | 3.000 |
| 5 horas × 4 personas × USD 60 | 1.200 |
| Total por incidente | 64.700 |
| Proyección anual (3 incidentes) | 194.100 |
| Costo anual estimado de observabilidad | 271,68 |

La exposición anual equivale a unas 714 veces el costo estimado de observabilidad. Bastaría evitar aproximadamente el 0,14 % de la pérdida anual para cubrir ese costo teórico. No representa ahorro garantizado ni ROI medido.

## 4.1 Dimensiones y optimización FinOps

El inyector utiliza tiempo, Service, Region, Rubro y Environment. Los valores históricos por ambiente y región deben cotejarse con el resumen del inyector antes de consignar cifras. Son datos simulados, no facturación real.

La latencia DNS y los reintentos pueden incrementar el consumo de cómputo, solicitudes y logs; esto podría elevar los costos de EC2, Lambda o CloudWatch. La relación es causalmente plausible, pero no fue medida conjuntamente: la serie histórica del inyector no coincide temporalmente con la ejecución del incidente.

Optimización propuesta: apagar la instancia de Desarrollo fuera del horario laboral cuando no se requiera monitoreo continuo. Con 22 días de 8 horas (176 h/mes), se ahorrarían 554 × USD 0,0208 = USD 11,52 mensuales de EC2, aproximadamente 51 % del costo base estimado. EBS y otros cargos persistentes no desaparecen. No aplicar esta medida a un sistema de monitoreo productivo que requiera cobertura permanente.

## 5. Limitaciones y riesgos

| Riesgo | Probabilidad | Mitigación |
| --- | --- | --- |
| Sin acceso a Billing / Cost Explorer | Alta | Declarar el alcance del rol labrole; usar telemetría y estimaciones. |
| Costos simulados, no facturación | Alta | Separar costos históricos, costos del entorno y pérdidas del post-mortem. |
| Cierre de sesión Learner Lab | Alta | Conservar JSON, configuraciones y grabación local. |
| Instancia única | Media | Para producción, separar componentes y evaluar redundancia. |
| Umbral absoluto de errores | Media | Complementar con tasa 5xx y alertas sobre SLO. |

## 6. Conclusión

La arquitectura detecta señales tempranas de degradación y permite relacionarlas con errores y latencia del negocio. La gerencia puede priorizar una inversión en observabilidad frente a una exposición anual de USD 194.100, sin asumir que toda la pérdida será evitada. Si se exige disponibilidad productiva continua o aumenta el volumen de telemetría, será necesario revisar capacidad, redundancia, retención y presupuesto.

Referencias: plantilla-justificacion-arquitectura.md; post-mortem-eft.md, secciones 1–7; guía paso a paso EFT, paso 15; pauta ADY1103; evidencias de laboratorio del 08-12-2026.