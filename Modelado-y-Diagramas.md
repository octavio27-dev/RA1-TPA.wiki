# 2. Modelado y Diagramas

## Diagrama UML de Casos de Uso
Modelado desarrollado para identificar las interacciones de los usuarios con las funcionalidades del sistema:
* **Actores:** `Cliente` y `Administrador`.
* **Casos de Uso:**
  * `Consultar Disponibilidad`
  * `Registrar Reserva` (incluye obligatoriamente `Validar Horario`)
  * `Encolar en Espera` (extiende a `Registrar Reserva` si el horario está ocupado)
  * `Cancelar Reserva`
  * `Promover Turno desde Cola` (extiende a `Cancelar Reserva` si existe lista de espera)
  * `Registrar Abono` y `Deshacer Operación`

<img width="460" height="610" alt="image" src="https://github.com/user-attachments/assets/b8717f2c-a1a4-494f-a0b5-5056609f1a3e" />


---

## Diagrama de Flujo del Proceso
Representa la lógica de decisión al solicitar un alquiler:
1. **Inicio:** El usuario completa los datos del formulario.
2. **Validación:** Se comprueba que no existan campos vacíos.
3. **Disponibilidad:** Se consulta si el horario está ocupado en la cancha elegida:
   * **SÍ:** Se añade a `colaEspera` (FIFO) con estado `"en espera"`.
   * **NO:** Se almacena en la lista principal con estado `"confirmada"` y se apila en el historial.
4. **Fin del proceso.**