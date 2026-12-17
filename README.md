# Automatización de rutas de envío

Guía inicial para diseñar una solución de asignación y optimización de rutas para una empresa de envíos que gestiona menos de 100 entregas al día.

> Este repositorio contiene una propuesta funcional, no una automatización ejecutable ni una integración activa con hojas de cálculo, mapas o sistemas de transporte. No incluir datos reales de clientes, credenciales ni claves de API.

## Objetivo

Proponer cada día la asignación de pedidos a los vehículos y el orden de las paradas, respetando capacidad, horarios y jornada de los conductores. El despachador revisa y aprueba el plan antes de enviarlo a los conductores.

## Alcance inicial

- Una operación local o regional, con uno o varios depósitos configurables.
- Menos de 100 envíos diarios.
- Importación inicial desde Excel o Google Sheets; la integración puede empezar mediante CSV.
- Planificación por lotes antes de la salida de los vehículos.
- Reoptimización propuesta para pedidos pendientes ante incidencias, siempre con aprobación del despachador.
- No incluye facturación, gestión de flota, cobros ni despacho automático sin supervisión.

## Datos de entrada

### Pedidos

Una fila por envío, con estos campos mínimos:

| Campo | Descripción |
| --- | --- |
| `order_id` | Identificador único del envío |
| `address` | Dirección de entrega |
| `latitude`, `longitude` | Coordenadas, si ya están disponibles |
| `delivery_date` | Fecha solicitada |
| `window_start`, `window_end` | Franja horaria, si aplica |
| `weight`, `volume` | Carga que ocupa el envío |
| `priority` | Prioridad acordada por la empresa |
| `status` | Estado del pedido |

### Vehículos y conductores

| Campo | Descripción |
| --- | --- |
| `vehicle_id` | Identificador del vehículo |
| `depot_id` | Depósito de salida y regreso, según corresponda |
| `weight_capacity`, `volume_capacity` | Capacidades máximas |
| `shift_start`, `shift_end` | Horario disponible |
| `service_type` | Tipos de envío que puede transportar |

Los nombres y formatos finales deben adaptarse a las hojas actuales. Los datos operativos reales deben permanecer en sistemas privados, no en este repositorio público.

## Flujo diario

1. Importar pedidos y disponibilidad de vehículos desde la hoja o CSV.
2. Validar identificadores, direcciones, coordenadas, capacidades y franjas horarias. Marcar los registros inválidos para corrección; no asignarlos automáticamente.
3. Obtener una matriz de tiempos y distancias de un proveedor de mapas autorizado.
4. Calcular una propuesta de rutas con un optimizador de problemas de rutas de vehículos, por ejemplo Google OR-Tools.
5. Mostrar las rutas y las excepciones al despachador para revisión y aprobación.
6. Exportar las rutas aprobadas al sistema o aplicación que utilizan los conductores.
7. Registrar entregas e incidencias. Ante una incidencia, proponer cambios solo para paradas pendientes y solicitar aprobación.

## Reglas de optimización

El optimizador debe respetar como mínimo:

- Capacidad de peso y volumen de cada vehículo.
- Horarios de entrega prometidos.
- Horario y duración de jornada del conductor.
- Depósito de salida y reglas de regreso.
- Zona y tipo de servicio permitido para el vehículo.
- Prioridades de servicio definidas por la empresa.

Entre las soluciones válidas, minimizar primero el coste operativo acordado (por ejemplo, tiempo o distancia total), sin sacrificar compromisos de entrega. Las reglas y penalizaciones requieren validación con operaciones antes de automatizar el despacho.

## Salida propuesta

Una fila por parada, con `route_id`, `vehicle_id`, `stop_order`, `order_id`, hora estimada y estado de aprobación. La salida destinada a conductores debe compartirse únicamente mediante los sistemas autorizados de la empresa.

## Arquitectura sugerida

- **Fuente:** Excel o Google Sheets existente.
- **Validación y orquestación:** proceso pequeño que importa datos, informa errores y genera la propuesta.
- **Optimización:** servicio de rutas con restricciones; OR-Tools es una opción a evaluar.
- **Tiempos de viaje:** API de mapas, con credenciales almacenadas en un gestor de secretos y no en hojas o código.
- **Revisión:** hoja o panel para aprobar, rechazar o corregir rutas.
- **Ejecución:** exportación al TMS o a la aplicación de conductores existente.

La selección del proveedor de mapas, integración y alojamiento depende de los sistemas y presupuesto de la empresa.

## Manejo de excepciones

- Dirección incompleta o no geocodificable: dejar el pedido sin asignar e indicar qué corregir.
- Capacidad insuficiente o ausencia de vehículo compatible: informar al despachador; no exceder restricciones.
- Entrega fallida, retraso o avería: recalcular solo las paradas que aún pueden cambiarse y presentar una nueva propuesta.
- Error de proveedor o del optimizador: conservar el plan aprobado anterior y comunicar el fallo; no generar un plan vacío como si fuera válido.

## Despliegue gradual

1. Medir durante varias semanas la operación actual y acordar reglas con despacho.
2. Probar con datos históricos y comparar la propuesta con rutas reales.
3. Ejecutar en modo de observación: calcular rutas sin enviarlas a conductores.
4. Pilotar en una zona o depósito, con aprobación humana obligatoria.
5. Ampliar gradualmente si los resultados cumplen los umbrales acordados.

Medir puntualidad, kilómetros por entrega, tiempo de planificación, utilización de capacidad y entregas fallidas frente a una línea base. Los objetivos numéricos deben acordarse usando datos reales; no se presuponen aquí.

## Privacidad y seguridad

Este repositorio es público. No subir pedidos reales, nombres, teléfonos, direcciones, ubicaciones de conductores, credenciales, claves de mapas ni exportaciones de producción. Usar datos sintéticos en ejemplos. Mantener la información identificable y las claves en sistemas privados autorizados.
