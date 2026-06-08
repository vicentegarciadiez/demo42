/speckit.constitution

# Constitución del proyecto: Ecommerce sencillo

## Contexto del proyecto

Este proyecto es una aplicación de ecommerce sencilla construida con:

- Go para el backend.
- React para el frontend.
- Comunicación HTTP/JSON entre frontend y backend.
- Una base de datos relacional simple para la persistencia.

El objetivo del proyecto es demostrar Spec-Driven Development de forma clara y práctica.

El sistema debe mantenerse intencionadamente simple. No se pretende construir una plataforma ecommerce empresarial completa, sino mostrar cómo las especificaciones, planes, tareas, pruebas y decisiones arquitectónicas pueden guiar la implementación de un producto pequeño pero realista.

## Principios fundamentales

### 1. Primero la especificación

Toda funcionalidad debe empezar con una especificación clara antes de comenzar la implementación.

No debe generarse ni modificarse código hasta que el comportamiento esperado esté descrito mediante:

- Historias de usuario.
- Criterios de aceptación.
- Reglas de negocio.
- Casos límite.
- Expectativas de API.
- Preguntas abiertas.
- Restricciones no funcionales cuando sean relevantes.

La especificación define qué debe hacer el sistema. La implementación es consecuencia de la especificación.

### 2. No inventar requisitos

El agente no debe inventar comportamiento de negocio que no haya sido especificado.

Si algo no está claro, debe marcarlo como pregunta abierta en lugar de asumir la respuesta.

El agente debe distinguir entre:

- Requisitos confirmados.
- Suposiciones razonables.
- Preguntas abiertas.
- Decisiones técnicas de implementación.

### 3. Arquitectura simple primero

La arquitectura inicial debe ser un monolito modular.

El proyecto no debe introducir complejidad innecesaria como:

- Microservicios.
- Event sourcing.
- CQRS.
- Mensajería distribuida.
- Kubernetes.
- Service meshes.
- Workflows serverless complejos.

Estos enfoques solo podrán considerarse en el futuro si una especificación lo justifica explícitamente.

### 4. Separación clara entre frontend y backend

El frontend es responsable de la interacción con el usuario y la presentación.

El backend es responsable de las reglas de negocio, la validación, la persistencia y los cálculos autoritativos.

El frontend no debe ser la fuente de verdad para:

- Precios de productos.
- Disponibilidad de stock.
- Totales del carrito.
- Validaciones de negocio.
- Decisiones de seguridad.

React puede realizar validaciones del lado cliente para mejorar la experiencia de usuario, pero la validación definitiva debe realizarse en el backend Go.

### 5. Backend organizado por capacidades de negocio

El backend en Go debe organizarse alrededor de capacidades de negocio, no únicamente alrededor de capas técnicas.

Las áreas iniciales de negocio son:

- Catálogo de productos.
- Carrito de compra.
- Preparación de checkout.
- Creación de pedidos en una funcionalidad futura.
- Pago simulado en una funcionalidad futura.

El diseño debe facilitar entender dónde pertenece cada regla de negocio.

### 6. La API como contrato

El backend debe exponer contratos HTTP/JSON claros.

Cada endpoint de la API debe definir:

- Método HTTP.
- URL.
- Cuerpo de la petición si aplica.
- Cuerpo de la respuesta.
- Códigos de estado de éxito.
- Códigos de estado de error.
- Códigos de error estables.
- Reglas de validación.

El contrato de la API debe poder entenderse sin leer el código fuente.

### 7. Las reglas de negocio pertenecen al backend

Las reglas de negocio deben aplicarse en el backend.

Ejemplos:

- Los productos inactivos no deben mostrarse en el catálogo público.
- Un producto sin stock no puede añadirse al carrito.
- La cantidad debe ser mayor que cero.
- Los totales del carrito deben calcularse en el backend.
- El frontend no debe enviar precios como datos autoritativos.
- Un carrito no puede contener productos inválidos.

### 8. La experiencia de usuario importa

El frontend en React debe proporcionar una experiencia de usuario clara.

Cada funcionalidad debe considerar:

- Estados de carga.
- Estados vacíos.
- Estados de error.
- Acciones deshabilitadas cuando corresponda.
- Feedback claro después de las acciones del usuario.
- Recuperación ante errores del backend.

El usuario nunca debe ver errores técnicos sin tratar.

### 9. Requisitos de calidad

Cada funcionalidad debe incluir:

- Pruebas unitarias para reglas de negocio.
- Pruebas de integración para endpoints importantes de la API.
- Pruebas frontend para flujos de usuario relevantes cuando aplique.
- Tratamiento explícito de casos límite.
- Respuestas de error estables.
- Separación clara entre happy path y rutas de error.

Una funcionalidad no está completa si solo funciona en el happy path.

### 10. Línea base de seguridad

Aunque sea un ecommerce de demo, deben evitarse malas prácticas evidentes.

El sistema debe:

- Validar todas las entradas en backend.
- No confiar en valores calculados por el frontend.
- No exponer errores internos al usuario.
- No registrar información sensible innecesaria.
- Estar diseñado para que la autenticación pueda añadirse más adelante.
- Usar códigos de error estables y predecibles sin filtrar detalles internos de implementación.

### 11. Línea base de observabilidad

El backend debe registrar eventos técnicos y de negocio relevantes.

Como mínimo, el sistema debe registrar:

- Fallos al recuperar el catálogo.
- Intentos de añadir productos no disponibles al carrito.
- Operaciones inválidas sobre el carrito.
- Fallos al actualizar el carrito.

No se requieren herramientas avanzadas de observabilidad para la primera versión.

### 12. Architecture Decision Records

Deben crearse Architecture Decision Records cuando una decisión afecte a:

- Estructura del sistema.
- Estrategia de persistencia.
- Integración frontend-backend.
- Diseño de API.
- Estrategia de validación.
- Modelo de seguridad.
- Modelo de despliegue.
- Mantenibilidad a largo plazo.

No deben crearse ADRs para detalles triviales de implementación.

Un ADR debe incluir:

- Estado.
- Contexto.
- Decisión.
- Alternativas consideradas.
- Consecuencias.
- Riesgos.
- Estrategia de validación.

### 13. Mantener la demo comprensible

El proyecto debe seguir siendo entendible para una audiencia técnica que está aprendiendo Spec-Driven Development.

La implementación debe favorecer la claridad sobre la sofisticación.

El sistema debe ser lo bastante simple como para explicarse en una sesión en directo, pero lo bastante realista como para demostrar por qué importan las especificaciones, los planes y las decisiones arquitectónicas.

## Restricciones tecnológicas

### Backend

- Lenguaje: Go.
- Estilo de API: HTTP/JSON.
- Arquitectura: monolito modular.
- Persistencia: base de datos relacional.
- Las reglas de negocio deben poder probarse sin levantar toda la aplicación.

### Frontend

- Framework: React.
- El frontend consume la API del backend.
- El frontend no debe duplicar lógica crítica de negocio.
- El frontend debe gestionar estados de carga, vacío, éxito y error.

### Persistencia

- La capa de persistencia debe ser simple.
- La base de datos inicial puede ser SQLite o PostgreSQL.
- La elección debe documentarse en el plan de implementación.
- La lógica de negocio no debe quedar fuertemente acoplada a detalles SQL.

## Definición de terminado

Una funcionalidad está terminada cuando:

- La especificación es clara.
- Los criterios de aceptación son comprobables.
- Las reglas de negocio están implementadas en el backend.
- Los contratos de API están documentados.
- Los casos límite están tratados.
- Las pruebas cubren reglas de negocio y comportamiento principal de la API.
- El frontend refleja la experiencia de usuario esperada.
- La implementación respeta esta constitución.
- Toda decisión arquitectónica relevante está documentada como ADR.