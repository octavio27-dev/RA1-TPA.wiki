```markdown
# 5. Conclusiones y Recomendaciones

## Conclusiones
1. Se diseñó e implementó exitosamente una solución web multiplataforma en 3 capas, demostrando la integración entre frontend nativo y un backend en Node.js.
2. La implementación de la estructura **Cola (FIFO)** optimiza la rentabilidad del complejo deportivo al asignar automáticamente turnos liberados sin intervención manual.
3. El uso de la estructura **Pila (LIFO)** provee trazabilidad y control sobre los últimos movimientos financieros y cancelaciones operativas.

## Recomendaciones
1. Implementar en la siguiente iteración persistencia en base de datos (como PostgreSQL o MongoDB) para conservar el estado de las reservas tras reiniciar el servidor(Opcional conectar con BD)
2. Añadir un canal de notificación automática (SMS o correo electrónico) para avisar al cliente cuando su reserva cambie de "en espera" a "confirmada"