# 4. Estructuras de Datos y Algoritmos

## Estructura Cola (FIFO - First In, First Out)
* **Justificación:** Resuelve el problema de turnos saturados. Cuando un horario se encuentra ocupado, las solicitudes adicionales entran a una cola donde el primer cliente que solicitó el cupo será el primero en ser atendido cuando se produzca una cancelación.
* **Métodos:**
  * `encolar(x)`: Inserta al final (`push`).
  * `desencolar()`: Retira del inicio (`shift`).
  * `buscarYSacar(pred)`: Localiza y extrae respetando el orden.

## Estructura Pila (LIFO - Last In, First Out)
* **Justificación:** Utilizada para la auditoría de operaciones críticas (confirmaciones, cancelaciones y abonos). Permite recuperar la última acción registrada en la cima y habilitar la reversión de estados (deshacer).
* **Métodos:**
  * `apilar(x)`: Inserta en el tope (`push`).
  * `desapilar()`: Remueve desde el tope (`pop`).

---

## Pseudocódigo del Algoritmo de Registro

```text
ALGORITMO RegistrarReserva
INICIO
    DEFINIR cliente, fecha, hora, cancha COMO TEXTO
    LEER cliente, fecha, hora, cancha

    SI (cliente = "" O fecha = "" O hora = "" O cancha = "") ENTONCES
        RETORNAR ERROR "Todos los campos son obligatorios"
    FIN SI

    SI horarioOcupado(cancha, fecha, hora) = VERDADERO ENTONCES
        nuevaReserva.estado <- "en espera"
        colaEspera.encolar(nuevaReserva)
        RETORNAR "Horario ocupado. Cliente asignado a cola de espera"
    SINO
        nuevaReserva.estado <- "confirmada"
        reservas.agregar(nuevaReserva)
        historial.apilar("Reserva confirmada")
        RETORNAR "Reserva confirmada exitosamente"
    FIN SI
FIN