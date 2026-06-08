/speckit.specify

# Funcionalidad: Catálogo de productos y carrito de compra

## Objetivo de la funcionalidad

Permitir que los visitantes consulten el catálogo de productos y añadan productos disponibles a un carrito de compra.

Esta funcionalidad representa el primer flujo útil de un ecommerce:

1. El usuario abre el catálogo.
2. El usuario ve los productos disponibles.
3. El usuario añade un producto al carrito.
4. El usuario ve el carrito actualizado.

La funcionalidad debe ser suficientemente sencilla para una demo de Spec-Driven Development, pero suficientemente realista para mostrar reglas de negocio, separación frontend/backend, contratos de API, casos límite y criterios de aceptación comprobables.

## Alcance

Esta funcionalidad incluye:

- Mostrar un catálogo público de productos.
- Mostrar la disponibilidad de los productos.
- Añadir productos disponibles a un carrito de compra.
- Devolver el carrito actualizado después de cada operación.
- Gestionar operaciones inválidas sobre el carrito.
- Mostrar estados claros en frontend: carga, catálogo vacío, éxito y error.

## Fuera de alcance

Esta funcionalidad no incluye:

- Autenticación de usuarios.
- Registro de usuarios.
- Checkout.
- Procesamiento real de pagos.
- Creación de pedidos.
- Administración de productos.
- Búsqueda de productos.
- Categorías de productos.
- Descuentos.
- Cupones.
- Cálculo de envío.
- Cálculo avanzado de impuestos.
- Soporte multi-moneda.
- Reserva de inventario.

## Actores

### Visitante

Usuario anónimo que navega por el ecommerce.

El visitante puede:

- Ver el catálogo público.
- Consultar si los productos están disponibles.
- Añadir productos disponibles al carrito.
- Ver un resumen del carrito actual.

El visitante no puede:

- Crear pedidos en esta funcionalidad.
- Pagar productos en esta funcionalidad.
- Gestionar productos.
- Autenticarse.

## Historia de usuario 1: Ver catálogo de productos

Como visitante,  
quiero ver el catálogo de productos,  
para poder decidir qué productos me interesa comprar.

### Criterios de aceptación

#### Escenario 1: Hay productos disponibles

Dado que existen productos activos en el catálogo,  
cuando el visitante abre la página del catálogo,  
entonces debe ver una lista de productos activos.

Y cada producto debe mostrar:

- Nombre del producto.
- Descripción breve.
- Precio.
- Moneda.
- Estado de disponibilidad.

#### Escenario 2: Producto activo con stock

Dado que un producto activo tiene stock mayor que cero,  
cuando el producto se muestra en el catálogo,  
entonces debe aparecer como disponible.

Y el visitante debe poder añadirlo al carrito.

#### Escenario 3: Producto activo sin stock

Dado que un producto activo tiene stock igual a cero,  
cuando el producto se muestra en el catálogo,  
entonces debe aparecer como no disponible.

Y el visitante no debe poder añadirlo al carrito.

#### Escenario 4: Producto inactivo

Dado que un producto está marcado como inactivo,  
cuando el visitante abre el catálogo,  
entonces ese producto no debe aparecer en el catálogo público.

#### Escenario 5: Catálogo vacío

Dado que no existen productos activos,  
cuando el visitante abre la página del catálogo,  
entonces debe ver un estado vacío explicando que no hay productos disponibles.

#### Escenario 6: El catálogo no puede cargarse

Dado que el backend no puede cargar el catálogo,  
cuando el visitante abre la página del catálogo,  
entonces el frontend debe mostrar un mensaje de error claro.

Y el frontend no debe mostrar datos parciales o inválidos como si fueran correctos.

## Historia de usuario 2: Añadir producto al carrito

Como visitante,  
quiero añadir un producto disponible a mi carrito,  
para poder preparar una compra futura.

### Criterios de aceptación

#### Escenario 1: Añadir producto disponible a carrito vacío

Dado que un producto activo tiene stock suficiente,  
y el visitante tiene un carrito vacío,  
cuando el visitante añade una unidad del producto al carrito,  
entonces el producto debe aparecer en el carrito con cantidad 1.

Y el subtotal del carrito debe ser calculado por el backend.

#### Escenario 2: Añadir dos veces el mismo producto

Dado que un producto activo tiene stock suficiente,  
y el producto ya está en el carrito con cantidad 1,  
cuando el visitante añade una unidad más del mismo producto,  
entonces la cantidad del producto en el carrito debe pasar a ser 2.

Y el subtotal del carrito debe ser recalculado por el backend.

#### Escenario 3: Añadir producto sin stock

Dado que un producto está activo pero no tiene stock,  
cuando el visitante intenta añadirlo al carrito,  
entonces el backend debe rechazar la operación.

Y el frontend debe mostrar un mensaje claro explicando que el producto no tiene stock.

#### Escenario 4: Añadir producto inactivo

Dado que un producto está inactivo,  
cuando el visitante intenta añadirlo al carrito,  
entonces el backend debe rechazar la operación.

Y el producto no debe añadirse al carrito.

#### Escenario 5: Añadir producto inexistente

Dado que el producto no existe,  
cuando el visitante intenta añadirlo al carrito,  
entonces el backend debe devolver un error de producto no encontrado.

Y el carrito no debe modificarse.

#### Escenario 6: Añadir cantidad inválida

Dado que el visitante intenta añadir una cantidad menor que 1,  
cuando el backend recibe la petición,  
entonces el backend debe rechazar la operación.

Y el carrito no debe modificarse.

#### Escenario 7: Añadir cantidad superior al stock

Dado que un producto tiene 2 unidades disponibles,  
cuando el visitante intenta añadir 3 unidades al carrito,  
entonces el backend debe rechazar la operación.

Y el frontend debe mostrar un mensaje claro explicando que no hay stock suficiente.

## Reglas de negocio

### Reglas del catálogo de productos

1. Solo los productos activos se muestran en el catálogo público.
2. Los productos activos con stock mayor que cero están disponibles.
3. Los productos activos con stock igual a cero no están disponibles.
4. Los productos inactivos no deben devolverse en la API pública de catálogo.
5. Los precios de productos deben venir del backend.
6. El frontend no debe calcular, sobrescribir ni modificar precios.
7. El catálogo puede consultarse sin autenticación.

### Reglas del carrito de compra

1. El carrito pertenece a una sesión anónima de visitante.
2. El carrito puede crearse implícitamente cuando el visitante añade el primer producto.
3. Solo pueden añadirse al carrito productos activos.
4. Solo pueden añadirse al carrito productos con stock suficiente.
5. La cantidad debe ser mayor que cero.
6. Si el producto ya existe en el carrito, la cantidad debe incrementarse.
7. La cantidad total en el carrito no debe superar el stock disponible.
8. El backend calcula los totales de línea y el subtotal del carrito.
9. El frontend no debe enviar precios como datos autoritativos.
10. Añadir productos al carrito no reserva stock.
11. El checkout y la creación de pedidos no forman parte de esta funcionalidad.

## Requisitos frontend

El frontend en React debe proporcionar una página de catálogo.

La página de catálogo debe:

- Cargar productos desde la API del backend.
- Mostrar un estado de carga mientras se cargan los productos.
- Mostrar un estado vacío cuando no hay productos activos.
- Mostrar un estado de error claro cuando el catálogo no puede cargarse.
- Mostrar nombre, descripción, precio, moneda y disponibilidad del producto.
- Diferenciar visualmente los productos no disponibles.
- Deshabilitar la acción de añadir al carrito para productos no disponibles.
- Permitir añadir productos disponibles al carrito.
- Mostrar feedback claro después de añadir un producto al carrito.
- Mostrar feedback claro cuando falla la operación de añadir al carrito.
- Mostrar el resumen actual del carrito después de actualizarlo.

El frontend no debe:

- Calcular precios de productos como fuente de verdad.
- Decidir la disponibilidad final de stock.
- Confiar en el estado local por encima de la validación del backend.
- Mostrar errores internos del backend al usuario.

## Requisitos backend

El backend en Go debe exponer endpoints de API para:

- Recuperar el catálogo público de productos.
- Añadir un producto al carrito.
- Devolver el carrito actualizado.

El backend debe:

- Validar todas las peticiones entrantes.
- Filtrar productos inactivos del catálogo público.
- Validar que el producto existe.
- Validar que el producto está activo.
- Validar la disponibilidad de stock.
- Validar la cantidad solicitada.
- Calcular los totales de línea.
- Calcular el subtotal del carrito.
- Devolver códigos de error estables.
- Evitar exponer errores internos de implementación.
- Mantener las reglas de negocio comprobables independientemente de los handlers HTTP.

## Expectativas de API

### Obtener catálogo de productos

Endpoint:

GET /api/products

Respuesta correcta:

Status: 200 OK

Cuerpo de respuesta:

{
  "products": [
    {
      "id": "prod_001",
      "name": "Camiseta básica",
      "description": "Camiseta de algodón 100%",
      "price": 19.99,
      "currency": "EUR",
      "stock": 12,
      "available": true
    },
    {
      "id": "prod_002",
      "name": "Sudadera gris",
      "description": "Sudadera unisex",
      "price": 49.99,
      "currency": "EUR",
      "stock": 0,
      "available": false
    }
  ]
}

Error de catálogo no disponible:

Status: 500 Internal Server Error

Cuerpo de respuesta:

{
  "error": {
    "code": "CATALOG_UNAVAILABLE",
    "message": "El catálogo de productos no está disponible temporalmente."
  }
}

### Añadir producto al carrito

Endpoint:

POST /api/cart/items

Cuerpo de petición:

{
  "productId": "prod_001",
  "quantity": 1
}

Respuesta correcta:

Status: 200 OK

Cuerpo de respuesta:

{
  "cart": {
    "id": "cart_123",
    "items": [
      {
        "productId": "prod_001",
        "name": "Camiseta básica",
        "unitPrice": 19.99,
        "currency": "EUR",
        "quantity": 1,
        "lineTotal": 19.99
      }
    ],
    "subtotal": 19.99,
    "currency": "EUR"
  }
}

Error de cantidad inválida:

Status: 400 Bad Request

Cuerpo de respuesta:

{
  "error": {
    "code": "INVALID_QUANTITY",
    "message": "La cantidad debe ser mayor que cero."
  }
}

Error de producto no encontrado:

Status: 404 Not Found

Cuerpo de respuesta:

{
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "El producto seleccionado no existe."
  }
}

Error de producto no disponible:

Status: 409 Conflict

Cuerpo de respuesta:

{
  "error": {
    "code": "PRODUCT_UNAVAILABLE",
    "message": "El producto seleccionado no está disponible."
  }
}

Error de producto sin stock:

Status: 409 Conflict

Cuerpo de respuesta:

{
  "error": {
    "code": "PRODUCT_OUT_OF_STOCK",
    "message": "El producto seleccionado no tiene stock."
  }
}

Error de stock insuficiente:

Status: 409 Conflict

Cuerpo de respuesta:

{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "No hay stock suficiente para la cantidad seleccionada."
  }
}

## Casos límite

1. El catálogo no tiene productos activos.
2. Todos los productos activos están sin stock.
3. Un producto tiene stock negativo por una inconsistencia de datos.
4. Un producto tiene precio inválido.
5. El catálogo de productos no puede cargarse.
6. El carrito no existe cuando se añade el primer producto.
7. El mismo producto se añade varias veces.
8. La cantidad solicitada es cero.
9. La cantidad solicitada es negativa.
10. La cantidad solicitada supera el stock disponible.
11. El producto existe pero está inactivo.
12. El producto no existe.
13. La actualización del carrito falla por errores de persistencia.
14. Dos pestañas del navegador intentan actualizar el carrito al mismo tiempo.
15. El frontend tiene datos de producto obsoletos y el backend rechaza la operación sobre el carrito.

## Preguntas abiertas

1. ¿Los productos no disponibles deben mostrarse en el catálogo o deben ocultarse?
2. ¿El catálogo debe soportar paginación en la primera versión?
3. ¿Los precios deben incluir IVA?
4. ¿El carrito debe persistir después de cerrar el navegador?
5. ¿Cuánto tiempo debe vivir un carrito anónimo?
6. ¿El carrito debe almacenarse en servidor, en cliente o en ambos?
7. ¿Añadir al carrito debe reservar stock?
8. ¿El frontend debe mostrar un mini-carrito o solo un resumen?
9. ¿La API debe devolver el número de unidades en stock o solo la disponibilidad?
10. ¿Los IDs de producto deben ser UUIDs, slugs o identificadores string generados?

## Decisiones iniciales para esta demo

Para esta primera versión:

1. Los productos no disponibles se mostrarán en el catálogo, pero no podrán añadirse al carrito.
2. No se requiere paginación.
3. Los precios se expresan en EUR.
4. Se asume que los precios incluyen IVA.
5. El carrito es anónimo.
6. El carrito se almacena en servidor.
7. Añadir productos al carrito no reserva stock.
8. El frontend muestra un resumen del carrito después de cada actualización.
9. Los IDs de producto son identificadores string.
10. La API puede devolver unidades de stock porque se trata de una demo sencilla.