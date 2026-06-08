/speckit.plan

Crea un plan de implementación para la funcionalidad Catálogo de productos y carrito de compra.

El proyecto es una aplicación ecommerce sencilla que usa:

- Go para el backend.
- React para el frontend.
- Comunicación HTTP/JSON.
- Una base de datos relacional simple.
- Arquitectura de monolito modular.

Sigue estrictamente la constitución del proyecto.

## Dirección técnica

Usa un monolito modular.

El backend debe organizarse alrededor de capacidades de negocio:

- catálogo
- carrito
- gestión compartida de API y errores
- infraestructura de persistencia

El frontend debe organizarse alrededor de funcionalidades visibles por el usuario:

- página de catálogo
- tarjeta de producto
- resumen de carrito
- cliente API
- estados visuales compartidos

No introduzcas microservicios, mensajería, CQRS, event sourcing ni complejidad arquitectónica innecesaria.

## Plan de backend

Diseña el backend en Go con separación clara entre:

- Handlers HTTP.
- DTOs de petición y respuesta.
- Casos de uso o servicios de aplicación.
- Modelos de dominio.
- Repositorios.
- Implementación de persistencia.
- Mapeo de errores.

El backend debe permitir probar las reglas de negocio sin depender de HTTP.

### Estructura backend sugerida

Usa una estructura similar a esta:

/backend
  /cmd
    /api
      main.go
  /internal
    /catalog
      product.go
      repository.go
      service.go
      handler.go
      dto.go
    /cart
      cart.go
      cart_item.go
      repository.go
      service.go
      handler.go
      dto.go
    /shared
      errors.go
      money.go
      http_errors.go
      validation.go
    /persistence
      db.go
      migrations
      catalog_repository_sql.go
      cart_repository_sql.go

Esta estructura puede adaptarse si el proyecto existente ya tiene una convención clara.

### Responsabilidades del backend

El backend debe implementar:

1. GET /api/products

Responsabilidades:

- Cargar productos activos.
- Excluir productos inactivos.
- Marcar productos como disponibles cuando el stock sea mayor que cero.
- Marcar productos como no disponibles cuando el stock sea cero.
- Devolver una respuesta JSON estable.
- Devolver una respuesta de error estable si el catálogo no puede cargarse.

2. POST /api/cart/items

Responsabilidades:

- Validar productId.
- Validar quantity.
- Cargar producto por ID.
- Rechazar productos inexistentes.
- Rechazar productos inactivos.
- Rechazar productos sin stock.
- Rechazar cantidades superiores al stock disponible.
- Crear carrito anónimo si es necesario.
- Añadir nuevo item al carrito o incrementar cantidad si ya existe.
- Recalcular totales de línea.
- Recalcular subtotal del carrito.
- Persistir el carrito actualizado.
- Devolver el carrito actualizado.

## Modelo de dominio

Crea modelos de dominio simples para:

### Product

Campos:

- ID.
- Nombre.
- Descripción.
- Precio.
- Moneda.
- Stock.
- Activo.

Comportamiento:

- Determinar si el producto está disponible.
- Determinar si la cantidad solicitada puede añadirse al carrito.

### Cart

Campos:

- ID.
- Items.
- Moneda.
- Subtotal.

Comportamiento:

- Añadir producto.
- Incrementar cantidad si el producto ya existe.
- Rechazar cantidad inválida.
- Rechazar cantidad superior al stock.
- Recalcular subtotal.

### Cart Item

Campos:

- ID de producto.
- Nombre de producto.
- Precio unitario.
- Moneda.
- Cantidad.
- Total de línea.

Comportamiento:

- Calcular total de línea a partir del precio unitario y la cantidad.

## Plan de persistencia

Usa una base de datos relacional simple.

Para la demo, prefiere SQLite salvo que el proyecto existente ya use PostgreSQL.

Tablas necesarias:

### products

Campos:

- id
- name
- description
- price_amount
- currency
- stock
- active
- created_at
- updated_at

### carts

Campos:

- id
- created_at
- updated_at

### cart_items

Campos:

- cart_id
- product_id
- quantity
- unit_price_amount
- currency
- created_at
- updated_at

Importante:

- Los precios de los items del carrito deben almacenarse cuando se añaden al carrito para preservar el estado del carrito.
- Los precios de producto deben leerse desde el backend, no enviarse desde el frontend.
- El stock no se reserva al añadir productos al carrito.

## Plan de contratos API

Crea o actualiza un contrato OpenAPI en:

/specs/[nombre-funcionalidad]/contracts/openapi.yaml

El contrato debe incluir:

- GET /api/products
- POST /api/cart/items
- Respuestas correctas.
- Respuestas de error.
- Códigos de error estables.
- Esquemas de petición.
- Esquemas de respuesta.

Usa esta forma de respuesta de error:

{
  "error": {
    "code": "CODIGO_ERROR_ESTABLE",
    "message": "Mensaje legible para una persona."
  }
}

Códigos de error requeridos:

- CATALOG_UNAVAILABLE
- INVALID_QUANTITY
- PRODUCT_NOT_FOUND
- PRODUCT_UNAVAILABLE
- PRODUCT_OUT_OF_STOCK
- INSUFFICIENT_STOCK
- CART_UPDATE_FAILED

## Plan de frontend

Diseña el frontend React con separación clara por funcionalidades.

Estructura sugerida:

/frontend
  /src
    /features
      /catalog
        CatalogPage.tsx
        ProductCard.tsx
        catalogApi.ts
        catalogTypes.ts
      /cart
        CartSummary.tsx
        cartApi.ts
        cartTypes.ts
    /shared
      ApiError.ts
      LoadingState.tsx
      ErrorMessage.tsx
      EmptyState.tsx
      money.ts

El frontend debe implementar:

### Página de catálogo

Responsabilidades:

- Recuperar productos desde GET /api/products.
- Mostrar estado de carga.
- Mostrar estado vacío.
- Mostrar estado de error.
- Renderizar tarjetas de producto.
- Deshabilitar el botón de añadir al carrito para productos no disponibles.
- Llamar a POST /api/cart/items al añadir un producto.
- Actualizar el resumen del carrito con la respuesta del backend.

### Tarjeta de producto

Responsabilidades:

- Mostrar nombre.
- Mostrar descripción.
- Mostrar precio.
- Mostrar disponibilidad.
- Mostrar acción de añadir al carrito.
- Deshabilitar la acción de añadir al carrito cuando el producto no está disponible.

### Resumen de carrito

Responsabilidades:

- Mostrar items actuales del carrito.
- Mostrar cantidades.
- Mostrar subtotal.
- Mostrar moneda.
- Actualizarse después de una respuesta correcta de añadir al carrito.

## Plan de pruebas

### Pruebas unitarias de backend

Crea pruebas unitarias para:

- Disponibilidad de producto.
- Cantidad inválida.
- Añadir producto a carrito vacío.
- Añadir dos veces el mismo producto.
- Rechazar producto inactivo.
- Rechazar producto sin stock.
- Rechazar cantidad superior al stock.
- Cálculo de subtotal del carrito.
- Cálculo de total de línea.

### Pruebas de integración de backend

Crea pruebas de integración para:

- GET /api/products devuelve productos activos.
- GET /api/products excluye productos inactivos.
- GET /api/products marca productos sin stock como no disponibles.
- POST /api/cart/items añade un producto disponible.
- POST /api/cart/items rechaza cantidad inválida.
- POST /api/cart/items rechaza producto inexistente.
- POST /api/cart/items rechaza producto inactivo.
- POST /api/cart/items rechaza stock insuficiente.
- POST /api/cart/items devuelve el carrito actualizado.

### Pruebas frontend

Crea pruebas frontend para:

- Estado de carga del catálogo.
- Estado vacío del catálogo.
- Estado de error del catálogo.
- Renderizado correcto de productos.
- Botón de añadir al carrito deshabilitado para productos no disponibles.
- Añadir al carrito correctamente actualiza el resumen.
- Un error del backend se muestra claramente al usuario.

## Plan de gestión de errores

Los errores del backend deben mapearse a respuestas API estables.

No expongas errores internos como errores SQL, stack traces o detalles de infraestructura.

El frontend debe convertir los errores de API en mensajes claros para el usuario.

Ejemplos:

PRODUCT_OUT_OF_STOCK

Mensaje para usuario:

"Este producto no tiene stock actualmente."

INSUFFICIENT_STOCK

Mensaje para usuario:

"No hay stock suficiente para la cantidad seleccionada."

CATALOG_UNAVAILABLE

Mensaje para usuario:

"No hemos podido cargar el catálogo. Inténtalo de nuevo más tarde."

## Plan de observabilidad

Añade logging simple en backend para:

- Fallo al cargar el catálogo.
- Operación inválida sobre el carrito.
- Intento de añadir producto inactivo.
- Intento de añadir producto sin stock.
- Fallo de persistencia del carrito.

No se requieren trazas distribuidas ni métricas avanzadas para esta primera versión.

## Plan de seguridad

El backend debe:

- Validar todas las entradas de petición.
- Ignorar cualquier precio enviado por el cliente.
- Evitar exponer errores internos.
- No confiar en el estado de disponibilidad del frontend.
- Aplicar todas las reglas del carrito en servidor.

El frontend debe:

- Tratar la validación del backend como definitiva.
- No calcular totales autoritativos.
- No mostrar detalles internos de errores.

## ADRs a crear

Crea ADRs para las siguientes decisiones:

### ADR 0001: Usar arquitectura de monolito modular

Motivo:

La demo de ecommerce es pequeña y debe mantenerse comprensible. Un monolito modular proporciona límites claros sin introducir complejidad de sistemas distribuidos.

### ADR 0002: Usar el backend como fuente de verdad para precios y validación de stock

Motivo:

El frontend no debe ser confiable para cálculos o validaciones críticas de negocio.

### ADR 0003: Usar API HTTP/JSON entre React y Go

Motivo:

Es una integración simple, explícita, fácil de demostrar y adecuada para el alcance del proyecto.

### ADR 0004: Usar carrito anónimo en servidor

Motivo:

El carrito debe sobrevivir a refrescos del frontend y la validación del backend debe seguir siendo autoritativa.

## Restricciones de implementación

No implementes:

- Autenticación.
- Checkout.
- Pago real.
- Administración de productos.
- Descuentos.
- Cupones.
- Envíos.
- Cálculo avanzado de impuestos.
- Microservicios.
- Mensajería.
- CQRS.
- Event sourcing.

Mantén la implementación centrada en:

- Catálogo de productos.
- Añadir al carrito.
- Validación backend.
- Contrato API.
- Experiencia de usuario en React.
- Pruebas.

## Entregables

El plan debe producir o actualizar:

- plan.md
- research.md si es necesario
- data-model.md
- contracts/openapi.yaml
- quickstart.md
- ADRs bajo /docs/adr si el flujo lo permite
- tasks.md en el siguiente paso

El plan debe ser lo bastante específico para que /speckit.tasks pueda generar tareas pequeñas, ordenadas e implementables.