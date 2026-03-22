# API de Productos

Esta es una API REST construida con FastAPI para gestionar productos. Utiliza SQLAlchemy para la base de datos SQLite y Pydantic para la validación de datos.

## Instalación

1. Asegúrate de tener Python instalado (versión 3.7 o superior).
2. Instala las dependencias:

```bash
pip install fastapi uvicorn sqlalchemy pydantic
```

## Ejecución

Para ejecutar la aplicación:

```bash
uvicorn main:app --reload
```

La API estará disponible en `http://localhost:8000`.

## Base de Datos

La aplicación utiliza SQLite como base de datos. El archivo `sql_app.db` se crea automáticamente al ejecutar la aplicación por primera vez.

## Endpoints

### GET /productos

Obtiene la lista de todos los productos.

- **URL**: `/productos`
- **Método**: `GET`
- **Respuesta exitosa**:
  - Código: 200
  - Contenido: Lista de productos

Ejemplo de respuesta:
```json
[
  {
    "id": 1,
    "nombre": "Producto 1",
    "precio": 10.99
  },
  {
    "id": 2,
    "nombre": "Producto 2",
    "precio": 25.50
  }
]
```

### GET /productos/{producto_id}

Obtiene un producto específico por su ID.

- **URL**: `/productos/{producto_id}`
- **Método**: `GET`
- **Parámetros de URL**:
  - `producto_id` (int): ID del producto
- **Respuesta exitosa**:
  - Código: 200
  - Contenido: Detalles del producto
- **Respuesta de error**:
  - Código: 404
  - Contenido: `{"detail": "No existe el producto"}`

Ejemplo de respuesta:
```json
{
  "id": 1,
  "nombre": "Producto 1",
  "precio": 10.99
}
```

### POST /productos

Crea un nuevo producto.

- **URL**: `/productos`
- **Método**: `POST`
- **Cuerpo de la solicitud**:
```json
{
  "nombre": "Nuevo Producto",
  "precio": 15.75
}
```
- **Respuesta exitosa**:
  - Código: 200
  - Contenido: El producto creado con su ID asignado

### PUT /productos/{producto_id}

Actualiza un producto existente.

- **URL**: `/productos/{producto_id}`
- **Método**: `PUT`
- **Parámetros de URL**:
  - `producto_id` (int): ID del producto a actualizar
- **Cuerpo de la solicitud**:
```json
{
  "nombre": "Producto Actualizado",
  "precio": 20.00
}
```
- **Respuesta exitosa**:
  - Código: 200
  - Contenido: El producto actualizado
- **Respuesta de error**:
  - Código: 404
  - Contenido: `{"detail": "No existe el producto"}`

### DELETE /productos/{producto_id}

Elimina un producto por su ID.

- **URL**: `/productos/{producto_id}`
- **Método**: `DELETE`
- **Parámetros de URL**:
  - `producto_id` (int): ID del producto a eliminar
- **Respuesta exitosa**:
  - Código: 200
  - Contenido: El producto eliminado
- **Respuesta de error**:
  - Código: 404
  - Contenido: `{"detail": "No existe el producto"}`

## Modelos de Datos

### ProductoCreate
```json
{
  "nombre": "string",
  "precio": "float"
}
```

### ProductoResponse
```json
{
  "id": "int",
  "nombre": "string",
  "precio": "float"
}
```

## Documentación Interactiva

FastAPI proporciona documentación automática e interactiva:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

Puedes usar estos para probar los endpoints directamente desde el navegador.