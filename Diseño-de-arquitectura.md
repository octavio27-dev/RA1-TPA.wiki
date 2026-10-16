# 3. Diseño de Arquitectura en 3 Capas

El sistema implementa una arquitectura por capas desacoplada para garantizar modularidad, mantenibilidad y escalabilidad:

### 1. Capa de Presentación (Frontend)
* **Tecnologías:** HTML5, CSS3 y JavaScript nativo.
* **Componentes:**
  * `public/index.html`: Formularios de captura de datos y tablas de turnos.
  * `public/style.css`: Estilos visuales y diseño responsivo.
  * `public/app.js`: Manejadores de eventos del DOM y peticiones asíncronas con la Fetch API.

### 2. Capa Lógica / Negocio (Backend)
* **Tecnologías:** Node.js con Express (`server.js`).
* **Responsabilidades:**
  * Exposición de endpoints RESTful (`/api/reservas`, `/api/cola`, `/api/historial`).
  * Validación de reglas de negocio (prevención de solapamiento de horarios).
  * Control del flujo de estados de reservas y llamadas a los métodos de las clases `Cola` y `Pila`.

### 3. Capa de Datos (Memoria Principal)
* **Implementación:** Estructuras de datos instanciadas en tiempo de ejecución:
  * Arreglo `reservas[]`: Contenedor global de registros.
  * Instancia `colaEspera`: Estructura tipo Cola (FIFO) para turnos en espera.
  * Instancia `historial`: Estructura tipo Pila (LIFO) para registro de eventos y auditoría.