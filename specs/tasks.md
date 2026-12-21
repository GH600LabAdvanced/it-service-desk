# Tareas — API de incidencias

Las tareas se consideran verificadas mediante los criterios de aceptación relacionados de [spec.md](./specs/spec.md). No incluyen generación de código en esta etapa de planificación.

## Base compartida

- [ ] **BASE-01 — Preparar persistencia SQLite**: persistir tickets y parametrizar las consultas. Verificar SEC-01.1.
- [ ] **BASE-02 — Definir auditoría de estados**: guardar evidencia suficiente para asociar una transición a su ticket, sin PII. Verificar US-03.4.

## US-01 — Crear una incidencia

- [ ] **US01-01 — Validar y crear ticket**: aceptar campos y límites definidos; crear estado inicial `open`; devolver `201`, ID y estado. Verificar US-01.1 y US-01.2.
- [ ] **US01-02 — Rechazar entrada inválida**: responder `422` y no persistir ticket cuando algún campo incumpla el contrato. Verificar US-01.3 y SEC-01.1.

## US-02 — Consultar incidencias

- [ ] **US02-01 — Listar tickets**: devolver los registros existentes. Verificar US-02.1.
- [ ] **US02-02 — Consultar por ID**: devolver el registro existente o `404` si no existe. Verificar US-02.2 y US-02.3.

## US-03 — Cambiar el estado

- [ ] **US03-01 — Validar y actualizar estado**: aceptar solo los estados del enum y devolver el registro actualizado. Verificar US-03.1 y US-03.2.
- [ ] **US03-02 — Manejar ID inexistente**: responder `404` sin crear auditoría. Verificar US-03.3.
- [ ] **US03-03 — Auditar de forma atómica**: persistir cambio y auditoría en una transacción; ante fallo no dejar solo una de las dos escrituras. Verificar US-03.4 y US-03.5.

## Calidad y seguridad

- [ ] **QA-01 — Probar US-01 y US-02**: usar base temporal; incluir entradas inválidas y `404`; ejecutar pytest y Ruff con las opciones disponibles en el proyecto.
- [ ] **QA-02 — Probar US-03**: cubrir estados aceptados, estado inválido, ID inexistente y atomicidad de auditoría.
- [ ] **SEC-01 — Revisar controles**: comprobar validación, SQL parametrizado, ausencia de PII y secretos, errores sin trazas y ejecución sin publicar puertos. Verificar SEC-01.1 y SEC-01.2.

## Dependencias

- BASE-01 precede a US01-01, US01-02, US02-01, US02-02 y US03-01.
- BASE-02 precede a US03-03.
- Las pruebas QA verifican la implementación de sus historias; SEC-01 revisa el conjunto implementado.
