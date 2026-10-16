# 1. Análisis de Requisitos del Sistema

## Historias de Usuario (HU)

### ID: HU-01 - Registrar Reserva
* **Como:** Cliente del complejo deportivo
* **Quiero:** Registrar una reserva indicando nombre, fecha, hora y cancha
* **Para:** Asegurar un turno de juego sin riesgo de duplicidad horaria
* **Criterios de Aceptación:**
  * El sistema valida que los campos no estén vacíos.
  * Si la cancha está ocupada en ese horario, se deriva automáticamente a lista de espera.
  * Si la cancha está libre, se genera la reserva confirmada.
* **Prioridad:** Alta | **Estado:** Finalizado

### ID: HU-02 - Consultar Disponibilidad
* **Como:** Cliente o Administrador
* **Quiero:** Visualizar el estado de ocupación de las canchas
* **Para:** Conocer los horarios libres antes de solicitar una reserva
* **Criterios de Aceptación:**
  * Debe listar las reservas existentes indicando su estado ("confirmada" / "en espera").
* **Prioridad:** Alta | **Estado:** Finalizado

### ID: HU-03 - Encolado en Lista de Espera (Cola FIFO)
* **Como:** Administrador
* **Quiero:** Registrar en una cola a los clientes interesados en turnos ya copados
* **Para:** Asignar el turno al primer cliente en espera si se cancela la reserva activa
* **Criterios de Aceptación:**
  * Se gestiona estrictamente bajo la regla FIFO (First In, First Out).
* **Prioridad:** Media | **Estado:** Finalizado

### ID: HU-04 - Cancelación y Auditoría (Pila LIFO)
* **Como:** Administrador
* **Quiero:** Cancelar una reserva y registrar la acción en una pila
* **Para:** Mantener auditoría de cancelaciones y promover al siguiente de la cola
* **Criterios de Aceptación:**
  * El registro cancelado se apila en el historial de eventos.
  * Si existen solicitudes en cola para ese mismo horario, el primer turno en espera pasa a confirmado.
* **Prioridad:** Media | **Estado:** Finalizado

---

## Requisitos Funcionales (RF)

| Código | Requisito | Descripción |
| :--- | :--- | :--- |
| **RF01** | Registrar reserva | Permite el ingreso de cliente, teléfono, fecha, hora y cancha sintética. |
| **RF02** | Consultar disponibilidad | Permite visualizar los horarios libres y ocupados en tiempo real. |
| **RF03** | Gestión de cola | Encola automáticamente al cliente cuando el horario solicitado está ocupado. |
| **RF04** | Cancelar reserva | Libera el cupo ocupado y promueve al siguiente turno en espera si existe. |
| **RF05** | Registro de abonos | Registra pagos confirmados y los apila en la estructura de historial. |

---

## Requisitos No Funcionales (RNF)

| Código | Requisito | Descripción |
| :--- | :--- | :--- |
| **RNF01** | Usabilidad | Interfaz intuitiva y accesible desde navegadores web estándar. |
| **RNF02** | Rendimiento | Respuestas en memoria menores a 1 segundo para cualquier operación. |
| **RNF03** | Compatibilidad | Visualización adecuada en dispositivos móviles y equipos de escritorio. |
| **RNF04** | Seguridad de datos | Validación de entradas obligatorias tanto en cliente como en backend. |