# Trabajo práctico intermedio - GODØ 3D

**Backend Developer - UTN BA**  
**Estudiante:** Sofía Paviskov  
**Base de datos:** MongoDB / Mongoose

## 1. Elección del dominio

Quiero hacer una aplicación para GODØ 3D, mi emprendimiento de impresiones 3D, donde los clientes puedan elegir productos, colores y hacer pedidos, y nosotros podamos administrar las ventas y los materiales disponibles.

La colección principal es productos y la colección referenciada es categorias. También agregué usuarios, pedidos y colores. Los filamentos no se venden: son el material con el que hacemos los productos.

## 2. Diagrama del modelo

```mermaid
erDiagram
    categorias ||--o{ productos : categoriaId
    usuarios ||--o{ pedidos : usuarioId
    productos }|--o{ pedidos : items.productoId
    colores }|--o{ productos : coloresDisponibles
    colores }|--o{ pedidos : items.colores.colorId
    usuarios {
        ObjectId _id PK
        String nombre
        String email
        String passwordHash
        String rol
        Boolean activo
    }
    categorias {
        ObjectId _id PK
        String nombre
        String descripcion
        Boolean activo
    }
    productos {
        ObjectId _id PK
        String nombre
        String descripcion
        ObjectId categoriaId FK
        Number precio
        String medidas
        Array imagenes
        Boolean personalizable
        Array coloresDisponibles
        Boolean activo
    }
    colores {
        ObjectId _id PK
        String nombre
        String tipoFilamento
        Number stockGramos
        Number costoPorKg
        Boolean activo
    }
    pedidos {
        ObjectId _id PK
        ObjectId usuarioId FK
        Array items
        String estado
        Date fechaCreacion
        Number total
    }
```

### Relaciones

- categorias → productos (1:N): cada producto tiene una categoría y una categoría puede tener varios productos.
- usuarios → pedidos (1:N): un cliente puede hacer varios pedidos.
- productos ↔ pedidos (N:M): un pedido puede incluir varios productos y un producto puede aparecer en distintos pedidos.
- colores ↔ productos (N:M): un color puede estar disponible para varios productos, y cada producto puede ofrecer varios colores.
- colores ↔ pedidos (N:M): cada pedido puede usar varios colores y un color puede elegirse en distintos pedidos.

### Campos de los arrays

| Campo | Estructura |
|---|---|
| productos.imagenes | Array de String (rutas de imágenes) |
| productos.coloresDisponibles | Array de ObjectId → colores |
| pedidos.items | Array de Object; productoId: ObjectId → productos; cantidad: Number; precioUnitario: Number; personalizacion: String; colores: Array de Object. |
| pedidos.items.colores | colorId: ObjectId → colores; parte: String (zona de la pieza). |

### Reglas del modelo

El rol puede ser admin o cliente. El administrador gestiona el catálogo, los colores y los pedidos; el cliente consulta el catálogo y sus propios pedidos.

Cada pedido tiene al menos un ítem y cada ítem al menos un color disponible para ese producto. La cantidad es un entero positivo. El precio, costo y stock no pueden ser negativos; los importes están en pesos argentinos y el stock en gramos. Si no hay personalización, el texto queda vacío.

Estados del pedido: pendiente, confirmado, en_produccion, listo, entregado y cancelado. El total es la suma de cantidad por precio unitario. La API deberá verificar las referencias antes de guardar. El stock se actualiza manualmente en esta primera versión.

## 3. Justificación de embeber vs. referenciar

**Categorías.** En el emprendimiento tenemos llaveros, cuadros y otros accesorios. Si guardo las categorías por separado, puedo cambiarles el nombre sin tener que editar producto por producto. Cada producto guarda el ID de su categoría.

**Colores.** Un cliente puede pedir un llavero en negro y otro puede querer el mismo en rojo y blanco. No quiero cargar un producto distinto por cada combinación. Por eso guardo los colores disponibles aparte, con el tipo de filamento y el stock que tenemos. El costo por kilo es un dato interno, no un precio de venta.

**Pedidos.** Un cliente puede volver a comprar y un producto puede aparecer en distintos pedidos, así que guardo sus IDs. Dentro de cada pedido dejo la cantidad, los colores elegidos, el texto o detalle de personalización y el precio unitario. Son datos propios de esa compra. Si después cambio el precio del llavero en el catálogo, los pedidos anteriores siguen teniendo el importe original.

## 4. Índices propuestos

| Campo | Tipo | Para qué sirve |
|---|---|---|
| _id (todas) | Único, automático | Buscar un documento por ID. |
| usuarios.email | Único | Evitar cuentas con el mismo correo (normalizado a minúsculas). |
| categorias.nombre | Único | No repetir categorías. |
| colores.nombre + tipoFilamento | Compuesto único | Evitar repetir una misma combinación de color y material. |
| productos.categoriaId | Simple | Filtrar el catálogo por categoría. |
| pedidos.usuarioId + fechaCreacion | Compuesto (1, -1) | Ver los últimos pedidos de un cliente. |
| pedidos.estado | Simple | Buscar los pedidos pendientes, listos, etc. |

## 5. Documentos de ejemplo

Dejé tres ejemplos por colección. Los nombres, precios, medidas, rutas de imágenes y stock son de prueba. Uso $oid para representar los ObjectId y $date para las fechas (Extended JSON de MongoDB). Los hashes de contraseña son ficticios.

### usuarios

```json
[
  {
    "_id": {"$oid": "000000000000000000000001"},
    "nombre": "Administración GODØ",
    "email": "admin@godo.example",
    "passwordHash": "HASH_FICTICIO_ADMIN",
    "rol": "admin",
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000002"},
    "nombre": "Camila Pérez",
    "email": "camila@example.com",
    "passwordHash": "HASH_FICTICIO_CAMILA",
    "rol": "cliente",
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000003"},
    "nombre": "Martín López",
    "email": "martin@example.com",
    "passwordHash": "HASH_FICTICIO_MARTIN",
    "rol": "cliente",
    "activo": true
  }
]
```

### categorias

```json
[
  {
    "_id": {"$oid": "00000000000000000000000b"},
    "nombre": "Llaveros",
    "descripcion": "Llaveros personalizados",
    "activo": true
  },
  {
    "_id": {"$oid": "00000000000000000000000c"},
    "nombre": "Decoración",
    "descripcion": "Cuadros y objetos decorativos",
    "activo": true
  },
  {
    "_id": {"$oid": "00000000000000000000000d"},
    "nombre": "Accesorios",
    "descripcion": "Soportes y objetos funcionales",
    "activo": true
  }
]
```

### colores

```json
[
  {
    "_id": {"$oid": "000000000000000000000015"},
    "nombre": "Negro",
    "tipoFilamento": "PLA",
    "stockGramos": 850,
    "costoPorKg": 24000,
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000016"},
    "nombre": "Blanco",
    "tipoFilamento": "PLA",
    "stockGramos": 620,
    "costoPorKg": 25000,
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000017"},
    "nombre": "Rojo",
    "tipoFilamento": "PLA",
    "stockGramos": 400,
    "costoPorKg": 27000,
    "activo": true
  }
]
```

### productos

```json
[
  {
    "_id": {"$oid": "00000000000000000000001f"},
    "nombre": "Llavero personalizado",
    "descripcion": "Llavero con nombre o logo a elección",
    "categoriaId": {"$oid": "00000000000000000000000b"},
    "precio": 2000,
    "medidas": "50 x 35 mm",
    "imagenes": ["/imagenes/llavero.jpg"],
    "personalizable": true,
    "coloresDisponibles": [
      {"$oid": "000000000000000000000015"},
      {"$oid": "000000000000000000000016"},
      {"$oid": "000000000000000000000017"}
    ],
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000020"},
    "nombre": "Cuadro line art",
    "descripcion": "Cuadro de líneas a partir de una foto",
    "categoriaId": {"$oid": "00000000000000000000000c"},
    "precio": 18000,
    "medidas": "200 x 150 mm",
    "imagenes": ["/imagenes/cuadro.jpg"],
    "personalizable": true,
    "coloresDisponibles": [
      {"$oid": "000000000000000000000015"},
      {"$oid": "000000000000000000000016"}
    ],
    "activo": true
  },
  {
    "_id": {"$oid": "000000000000000000000021"},
    "nombre": "Soporte para celular",
    "descripcion": "Soporte de escritorio para celular",
    "categoriaId": {"$oid": "00000000000000000000000d"},
    "precio": 6500,
    "medidas": "80 x 90 mm",
    "imagenes": ["/imagenes/soporte.jpg"],
    "personalizable": false,
    "coloresDisponibles": [
      {"$oid": "000000000000000000000015"},
      {"$oid": "000000000000000000000016"},
      {"$oid": "000000000000000000000017"}
    ],
    "activo": true
  }
]
```

### pedidos

```json
[
  {
    "_id": {"$oid": "000000000000000000000029"},
    "usuarioId": {"$oid": "000000000000000000000002"},
    "items": [
      {
        "productoId": {"$oid": "00000000000000000000001f"},
        "cantidad": 2,
        "precioUnitario": 2000,
        "personalizacion": "Iniciales C y M",
        "colores": [
          {
            "colorId": {"$oid": "000000000000000000000015"},
            "parte": "base"
          },
          {
            "colorId": {"$oid": "000000000000000000000016"},
            "parte": "texto"
          }
        ]
      },
      {
        "productoId": {"$oid": "000000000000000000000021"},
        "cantidad": 1,
        "precioUnitario": 6500,
        "personalizacion": "",
        "colores": [
          {
            "colorId": {"$oid": "000000000000000000000016"},
            "parte": "pieza completa"
          }
        ]
      }
    ],
    "estado": "confirmado",
    "fechaCreacion": {"$date": "2026-12-01T12:00:00Z"},
    "total": 10500
  },
  {
    "_id": {"$oid": "00000000000000000000002a"},
    "usuarioId": {"$oid": "000000000000000000000003"},
    "items": [
      {
        "productoId": {"$oid": "000000000000000000000020"},
        "cantidad": 1,
        "precioUnitario": 18000,
        "personalizacion": "Retrato de pareja",
        "colores": [
          {
            "colorId": {"$oid": "000000000000000000000015"},
            "parte": "pieza completa"
          }
        ]
      }
    ],
    "estado": "en_produccion",
    "fechaCreacion": {"$date": "2026-12-02T12:00:00Z"},
    "total": 18000
  },
  {
    "_id": {"$oid": "00000000000000000000002b"},
    "usuarioId": {"$oid": "000000000000000000000002"},
    "items": [
      {
        "productoId": {"$oid": "00000000000000000000001f"},
        "cantidad": 3,
        "precioUnitario": 2000,
        "personalizacion": "Nombre Luna en los tres llaveros",
        "colores": [
          {
            "colorId": {"$oid": "000000000000000000000017"},
            "parte": "base"
          },
          {
            "colorId": {"$oid": "000000000000000000000016"},
            "parte": "texto"
          }
        ]
      }
    ],
    "estado": "entregado",
    "fechaCreacion": {"$date": "2026-12-03T12:00:00Z"},
    "total": 6000
  }
]
```
