# Especificación: API de incidencias

## Objetivo y alcance

Permitir registrar, consultar y cambiar el estado de incidencias ficticias mediante una API local. La interfaz de uso y exploración es Swagger en `/docs`; no se requiere una interfaz HTML adicional.

Esta API es una demostración local, no un sistema autenticado de producción. No debe manejar información personal ni publicar puertos.

## Requisitos funcionales

### US-01 — Crear una incidencia

**Como** usuario de la demostración, **quiero** registrar una incidencia, **para** disponer de un ticket consultable.

- `POST /tickets` recibe `title`, `description` y `priority`.
- `title` debe tener entre 1 y 120 caracteres y no puede contener solo espacios en blanco.
- `description` debe tener entre 1 y 1000 caracteres.
- `priority` debe ser `low`, `medium` o `high`.
- Si la entrada es válida, se crea el ticket y se responde `201` con su `id` y `status: "open"`.
- Si la entrada es inválida, se responde `422`.

### US-02 — Consultar incidencias

**Como** usuario de la demostración, **quiero** listar y consultar tickets, **para** revisar las incidencias registradas.

- `GET /tickets` devuelve una lista de tickets.
- `GET /tickets/{id}` devuelve el ticket correspondiente al identificador existente.
- Para un identificador inexistente, `GET /tickets/{id}` responde `404`.

### US-03 — Cambiar el estado de una incidencia

**Como** usuario de la demostración, **quiero** cambiar el estado de un ticket, **para** reflejar su progreso.

- `PATCH /tickets/{id}/status` acepta `open`, `in_progress` o `resolved`.
- Para un ticket existente y una entrada válida, responde con el ticket actualizado.
- Para un identificador inexistente, responde `404`.
- Una entrada inválida responde `422`.
- Cada cambio de estado se registra en la tabla `audit`.
- La actualización del ticket y su registro de auditoría se realizan en una misma transacción: si una parte falla, no queda aplicada solo la otra.

## Requisitos transversales

- Persistencia en SQLite y consultas SQL parametrizadas.
- Validar las entradas; no exponer secretos ni aceptar PII.
- Los errores no deben incluir trazas internas.
- La aplicación debe mantenerse en el ámbito de demostración local y no publicar puertos.
- Swagger `/docs` es la interfaz prevista.

## Criterios de aceptación verificables

| ID | Verificación | Resultado esperado |
|---|---|---|
| US-01.1 | Crear un ticket con título y descripción dentro de sus límites y prioridad `low`. | `201`; respuesta con `id` y `status: "open"`; el ticket queda persistido. |
| US-01.2 | Repetir la creación con prioridades `medium` y `high`. | Cada solicitud válida crea un ticket con esa prioridad. |
| US-01.3 | Probar título vacío, título de más de 120 caracteres, título solo de espacios, descripción vacía o de más de 1000 caracteres, y prioridad fuera del enum. | Cada solicitud inválida responde `422` y no crea un ticket. |
| US-02.1 | Listar después de crear uno o más tickets. | `GET /tickets` devuelve una lista que contiene los tickets creados. |
| US-02.2 | Consultar el ID de un ticket existente. | Se devuelve el registro de ese ticket. |
| US-02.3 | Consultar un ID inexistente. | Se responde `404`. |
| US-03.1 | Cambiar un ticket existente a cada uno de `open`, `in_progress` y `resolved`. | Se devuelve el registro actualizado con el estado solicitado. |
| US-03.2 | Enviar un estado no permitido. | Se responde `422` y el estado del ticket no cambia. |
| US-03.3 | Cambiar el estado de un ID inexistente. | Se responde `404` y no se crea una entrada de auditoría para ese ID. |
| US-03.4 | Consultar la auditoría después de un cambio válido. | Existe una entrada asociada al ticket que permite verificar la transición realizada. |
| US-03.5 | Simular un fallo al registrar auditoría durante un cambio de estado. | No queda persistido el cambio de estado sin su auditoría, ni una auditoría sin el cambio correspondiente. |
| SEC-01.1 | Revisar las consultas SQLite y probar entradas inválidas. | Las consultas usan parámetros y la API valida entradas antes de persistirlas. |
| SEC-01.2 | Revisar errores y configuración de ejecución. | Las respuestas no exponen trazas internas y el servicio no publica puertos. |

## Decisiones y cuestiones no especificadas

- La respuesta exitosa de `PATCH` se interpreta como `200` con el registro actualizado, siguiendo el patrón HTTP habitual para una actualización que devuelve representación.
- No se define una máquina de estados más restrictiva: el contrato enumera los estados aceptados, pero no prohíbe transiciones entre ellos.
- El contrato no define el comportamiento de un `PATCH` que envía el estado que el ticket ya tiene. Debe resolverse antes de fijar una prueba para ese caso; no cambia los criterios anteriores.
- El contrato no fija el tipo de `id`, el formato completo de las respuestas de error ni las columnas de `audit`. La implementación debe definirlos sin contradecir los requisitos anteriores y sin almacenar PII.

Estado: aprobada para el laboratorio