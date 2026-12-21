# Plan de trabajo — API de incidencias

## Objetivo

Implementar el contrato de [spec.md](./specs/spec.md) en etapas pequeñas, manteniendo el alcance de demostración local y respetando SEC-01.

## Secuencia

1. **Preparar persistencia compartida**: usar SQLite y consultas parametrizadas; definir el registro de ticket y la tabla `audit` con los datos mínimos para identificar la incidencia y verificar cada transición, sin PII.
2. **Implementar US-01 y US-02**: creación, listado y consulta individual; validar campos y respuestas de error según la especificación.
3. **Añadir pruebas de US-01 y US-02** con almacenamiento temporal, casos inválidos y consulta de ID inexistente.
4. **Implementar US-03**: validar el estado destino, distinguir IDs inexistentes, escribir el cambio y su entrada de auditoría en una transacción.
5. **Añadir pruebas de US-03**: estados aceptados, entrada inválida, ID inexistente y consistencia ante fallo de auditoría.
6. **Verificar el conjunto**: ejecutar las comprobaciones locales del proyecto (incluidos Ruff y pytest con cobertura si están configurados) y revisar los criterios SEC-01.

## Decisiones de planificación

- El estado del proyecto indica que la infraestructura está completada; el trabajo comienza por las especificaciones y después sigue el orden US-01/US-02 antes de US-03.
- Aislar las pruebas de la base persistente usando la variable `TICKET_DB`, según el flujo definido para el desarrollador y QA.
- El registro de auditoría debe permitir comprobar qué ticket cambió y cuál fue la transición. Los detalles de columnas no se fijan aquí porque el contrato no los especifica.
- La operación de US-03 debe ser atómica entre la actualización y la auditoría, según el flujo previsto para esa historia.
- No se añade autenticación: es una demostración local, no un sistema de producción. No publicar puertos y no incluir PII.
- Swagger `/docs` es la interfaz; no construir interfaz HTML adicional.

## Verificación y salida

Cada etapa se considera terminada cuando satisface los criterios de aceptación de su historia en [spec.md](./specs/spec.md). Las pruebas automatizadas y los comandos de calidad corresponden a las etapas de desarrollo/QA; esta tarea de planificación no ejecuta pruebas de código.
