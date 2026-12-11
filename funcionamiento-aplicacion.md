# Cómo funciona la aplicación de gestión del catering

> Documento interno del equipo para que todos tengamos la misma idea del producto antes de diseñar la arquitectura, la base de datos y la interfaz.

---

## 1. Qué es, en una frase

Es una **aplicación web interna** para la cocina de un catering que controla el recorrido de los alimentos dentro de la empresa:

```
Entra materia prima (albarán)  →  se guarda en almacén  →  se cocina siguiendo escandallos  →  sale un producto elaborado con su etiqueta
```

Alrededor de ese recorrido están: el **login con permisos por puesto**, la **generación de PDF e impresión** y el **historial** de quién hizo qué y cuándo.

---

## 2. Quién la usa

Cada usuario tiene **un único perfil** y solo ve lo que le corresponde a su puesto.

| Perfil | Qué hace en la aplicación |
|---|---|
| **Administrativo** | Registra los albaranes, gestiona los almacenes, crea las facturas e imprime albaranes, escandallos y etiquetas. |
| **Cocinero** | Consulta e imprime escandallos para cocinar. No puede modificarlos sin aprobación. |
| **Jefe de cocina** | Gestiona los almacenes, modifica escandallos y etiquetas e imprime. |
| **Nutricionista** | Modifica escandallos (incluida la trazabilidad) y etiquetas. |

### Matriz de permisos

| Acción | Administrativo | Cocinero | Jefe de cocina | Nutricionista |
|---|:-:|:-:|:-:|:-:|
| Registrar / modificar / cancelar albaranes | ✅ | ❌ | ❌ | ❌ |
| Gestionar almacenes | ✅ | ❌ | ✅ | ❌ |
| Consultar escandallos | ✅ | ✅ | ✅ | ✅ |
| Modificar escandallos | ❌ | ⚠️ con aprobación | ✅ | ✅ |
| Modificar trazabilidad | ❌ | ❌ | ❌ | ✅ |
| Modificar etiquetas | ❌ | ❌ | ✅ | ✅ |
| Imprimir / PDF | ✅ | ✅ (escandallos) | ✅ (escandallos) | ❓ pendiente |
| Facturas | ✅ | ❌ | ❌ | ❌ |

> ⚠️ Los permisos se comprueban **en la API**, no solo ocultando botones en la interfaz (RNF02).

---

## 3. El recorrido completo con un ejemplo

### Paso 1 · Llega la mercancía → **Recepción**

El lunes llega el camión de *Frutas García* con su **albarán**:

| Producto | Cantidad | Caducidad |
|---|---|---|
| Tomate | 20 kg | 12/12/2026 |
| Cebolla | 10 kg | 30/12/2026 |
| Aceite de oliva | 5 l | 01/06/2027 |

La **administrativa** introduce el albarán en la aplicación: proveedor, nº de referencia, fecha de recepción y, por cada producto, la cantidad y la caducidad.

- Si falta un dato o una fecha no es válida, la aplicación **marca el campo erróneo y no borra lo ya escrito**.
- Si todo va bien, muestra un **mensaje de confirmación** y guarda **quién y cuándo** lo registró.
- Durante un **plazo limitado** se puede modificar o cancelar.

Estos productos son **materia prima (MP)**: alimentos sin elaborar, tal como los vende el proveedor.

### Paso 2 · Se guarda → **Almacenes**

La materia prima se coloca según su conservación:

- 🧊 **Frío**: tomate, cebolla…
- 📦 **Seco**: aceite, harina, legumbres…
- ❄️ **Congelado**: pescado, carne congelada…

La aplicación permite **buscar rápido** un producto y ver de cada almacén **qué hay, cuánto queda y cuándo caduca**.

### Paso 3 · La receta → **Escandallo**

Un **escandallo** es la ficha técnica de un plato: qué ingredientes lleva, en qué cantidad, cómo se elabora y cuánto cuesta por ración.

**Los ingredientes de un escandallo son las materias primas del almacén.**

Ejemplo: *Gazpacho – 10 raciones*

| Ingrediente | Precio de compra | Cantidad usada | Coste |
|---|---|---|---|
| Tomate | 30 € / 20 kg = 1,50 €/kg | 2 kg | 3,00 € |
| Cebolla | 12 € / 10 kg = 1,20 €/kg | 0,5 kg | 0,60 € |
| Aceite | 25 € / 5 l = 5,00 €/l | 0,2 l | 1,00 € |
| **Total** | | | **4,60 €** |

**Coste por ración = 4,60 € / 10 = 0,46 €**

Fórmula (CU-04):

```
Coste del escandallo = Σ (Precio de compra ÷ Cantidad comprada × Cantidad utilizada) ÷ Nº de raciones
```

- Los **cocineros** lo consultan e imprimen para cocinar.
- Solo el **jefe de cocina** y la **nutricionista** pueden cambiarlo (sustituir o quitar ingredientes, cambiar datos).
- Si un **cocinero** quiere cambiarlo, necesita la **aprobación del jefe de cocina y de la nutricionista**.

### Paso 4 · El plato terminado → **Etiqueta**

El gazpacho ya hecho lleva una **etiqueta** con: nombre, ingredientes, fecha de elaboración, fecha de caducidad y nº de referencia. Así se sabe qué lleva cada producto elaborado y de dónde viene (**trazabilidad**).

### Paso 5 · Las facturas → **Facturas de recepción**

⚠️ **No son facturas a clientes.** Son las facturas **de los proveedores** por la mercancía recibida. Se crean **a partir del albarán** del paso 1 (proveedor, productos, cantidades y fechas ya rellenados) añadiendo los **precios**.

### Transversal · Documentos, PDF e historial

- **Centro de impresión**: se buscan documentos por categoría (albaranes, escandallos, etiquetas) y se genera su **PDF** para consultarlo o imprimirlo.
- **Historial**: toda operación queda registrada con **fecha y usuario**.

---

## 4. Lo que la aplicación NO hace

Ningún requisito menciona estas funciones, así que **quedan pendientes de debatir su implementacion**:

- ❌ Clientes, pedidos o eventos
- ❌ **Menús para vender**
- ❌ Envíos o reparto del catering
- ❌ **Cobros o pasarela de pago**
- ❌ **Notificaciones por correo**

La aplicación **termina en el producto elaborado y etiquetado**. Es gestión interna de cocina, no de ventas.

---

## 5. Módulos y versiones

| Versión | Módulo | Contenido |
|---|---|---|
| **1.0 (MVP)** | Recepción + seguridad | Login, permisos, registro y consulta de albaranes, validaciones, confirmación, historial |
| 1.1 | Almacenes | Frío / seco / congelado, búsqueda, cantidades y caducidades |
| 1.2 | Escandallos y etiquetas | Consulta, modificación, aprobación, trazabilidad |
| 1.3 | Documentos | Impresión y PDF |
| 1.4 | Facturas | Facturas de recepción a partir del albarán |

---

## 6. Glosario rápido

| Término | Significado |
|---|---|
| **Materia prima (MP)** | Producto sin elaborar que llega del proveedor. |
| **Albarán de recepción** | Documento que acompaña a la mercancía: qué llega, cuánto, de quién y cuándo. |
| **Escandallo** | Ficha técnica de un plato: ingredientes, cantidades, elaboración y coste por ración. |
| **Producto elaborado** | Plato ya cocinado a partir de un escandallo. |
| **Etiqueta** | Identificación del producto elaborado: ingredientes, fechas y referencia. |
| **Trazabilidad** | Poder seguir el recorrido de un producto: de qué albarán y lote viene cada ingrediente. |

---

# 7. Primera idea de la base de datos

> ⚠️ **Borrador para discutir en equipo.** Recoge las entidades que se ven claras en los requisitos. Los atributos son los clave, no todos.

## 7.1. Diagrama entidad-relación

```mermaid
erDiagram
    USUARIO ||--o{ ALBARAN : registra
    USUARIO ||--o{ HISTORIAL : realiza
    PROVEEDOR ||--o{ ALBARAN : entrega
    ALBARAN ||--|{ DETALLE_ALBARAN : contiene
    PRODUCTO ||--o{ DETALLE_ALBARAN : "se recibe en"
    DETALLE_ALBARAN ||--o{ EXISTENCIA : "da lugar a"
    ESCANDALLO ||--|{ ESCANDALLO_INGREDIENTE : lleva
    PRODUCTO ||--o{ ESCANDALLO_INGREDIENTE : "se usa en"
    ESCANDALLO ||--o{ ETIQUETA : "se etiqueta con"
    ALBARAN ||--o| FACTURA : "se factura en"
    FACTURA ||--|{ DETALLE_FACTURA : contiene
    DETALLE_ALBARAN ||--o| DETALLE_FACTURA : "tiene precio en"

    USUARIO {
        int id PK
        varchar nombre
        varchar username UK
        varchar password_hash
        enum rol "ADMINISTRATIVO, COCINERO, JEFE_COCINA, NUTRICIONISTA"
        boolean activo
    }
    PROVEEDOR {
        int id PK
        varchar nombre
        varchar cif UK
        varchar telefono
    }
    PRODUCTO {
        int id PK
        varchar nombre UK
        varchar unidad "kg, l, ud"
        enum tipo_almacen "FRIO, SECO, CONGELADO"
    }
    ALBARAN {
        int id PK
        varchar num_referencia
        int proveedor_id FK
        date fecha_recepcion
        enum estado "REGISTRADO, CANCELADO"
        int creado_por FK
        datetime creado_en
    }
    DETALLE_ALBARAN {
        int id PK
        int albaran_id FK
        int producto_id FK
        decimal cantidad
        date fecha_caducidad
    }
    EXISTENCIA {
        int id PK
        int detalle_albaran_id FK
        enum tipo_almacen "FRIO, SECO, CONGELADO"
        decimal cantidad_actual
    }
    ESCANDALLO {
        int id PK
        varchar num_referencia UK
        varchar nombre
        int raciones
        text elaboracion
        date fecha_creacion
        date fecha_caducidad
    }
    ESCANDALLO_INGREDIENTE {
        int escandallo_id PK, FK
        int producto_id PK, FK
        decimal cantidad
    }
    ETIQUETA {
        int id PK
        int escandallo_id FK
        varchar num_referencia UK
        date fecha_elaboracion
        date fecha_caducidad
    }
    FACTURA {
        int id PK
        varchar num_factura
        int albaran_id FK
        date fecha
        decimal total
    }
    DETALLE_FACTURA {
        int id PK
        int factura_id FK
        int detalle_albaran_id FK
        decimal cantidad
        decimal precio_unitario
    }
    HISTORIAL {
        int id PK
        int usuario_id FK
        datetime fecha
        varchar entidad
        int entidad_id
        varchar accion "CREAR, MODIFICAR, CANCELAR"
    }
```

## 7.2. Entidades

| Entidad | Para qué sirve | Atributos clave | Versión |
|---|---|---|---|
| **USUARIO** | Personas que entran en la aplicación | `username`, `password_hash` (BCrypt), `rol` | 1.0 |
| **PROVEEDOR** | Empresas que suministran la materia prima | `nombre`, `cif` | 1.0 |
| **PRODUCTO** | Catálogo de materias primas (tomate, aceite…) | `nombre`, `unidad`, `tipo_almacen` habitual | 1.0 |
| **ALBARAN** | Cabecera del albarán: de quién y cuándo | `num_referencia`, `proveedor_id`, `fecha_recepcion`, `estado`, `creado_por`, `creado_en` | 1.0 |
| **DETALLE_ALBARAN** | Cada producto que viene en un albarán | `producto_id`, `cantidad`, `fecha_caducidad` | 1.0 |
| **HISTORIAL** | Registro de operaciones (quién, qué, cuándo) | `usuario_id`, `fecha`, `entidad`, `entidad_id`, `accion` | 1.0 |
| **EXISTENCIA** | Lo que hay ahora en cada almacén (stock por lote) | `detalle_albaran_id`, `tipo_almacen`, `cantidad_actual` | 1.1 |
| **ESCANDALLO** | Ficha técnica de un plato | `num_referencia`, `nombre`, `raciones`, `elaboracion`, fechas | 1.2 |
| **ESCANDALLO_INGREDIENTE** | Qué materias primas lleva un escandallo y cuánto | `escandallo_id`, `producto_id`, `cantidad` | 1.2 |
| **ETIQUETA** | Identificación de un producto elaborado | `escandallo_id`, `num_referencia`, fechas | 1.2 |
| **FACTURA** | Factura del proveedor asociada a un albarán | `num_factura`, `albaran_id`, `fecha`, `total` | 1.4 |
| **DETALLE_FACTURA** | Precio de cada línea del albarán facturada | `detalle_albaran_id`, `cantidad`, `precio_unitario` | 1.4 |

## 7.3. Relaciones

| Relación | Cardinalidad | Explicación |
|---|---|---|
| PROVEEDOR → ALBARAN | 1 : N | Un proveedor entrega muchos albaranes; cada albarán es de un proveedor. |
| ALBARAN → DETALLE_ALBARAN | 1 : N | Un albarán trae varios productos. |
| PRODUCTO → DETALLE_ALBARAN | 1 : N | Un producto aparece en muchos albaranes. |
| DETALLE_ALBARAN → EXISTENCIA | 1 : N | Lo recibido entra en almacén; se puede repartir o mover. Así cada existencia sabe de qué entrega viene (**trazabilidad**). |
| ESCANDALLO ↔ PRODUCTO | N : M | Un escandallo lleva muchos productos y un producto está en muchos escandallos → tabla intermedia **ESCANDALLO_INGREDIENTE** con la `cantidad`. |
| ESCANDALLO → ETIQUETA | 1 : N | Cada vez que se elabora un plato se genera su etiqueta. |
| ALBARAN → FACTURA | 1 : 0..1 | Un albarán se factura como mucho una vez. |
| FACTURA → DETALLE_FACTURA | 1 : N | Cada línea de factura pone precio a una línea del albarán. |
| USUARIO → ALBARAN / HISTORIAL | 1 : N | Quién registró cada albarán y cada operación. |

## 7.4. Decisiones tomadas en este borrador

1. **Albarán con cabecera + líneas.** Un albarán real trae varios productos; si no, se repiten el proveedor y la referencia en cada fila.
2. **Catálogo de productos y proveedores.** Evita que el mismo producto aparezca escrito de formas distintas y permite buscar y relacionar con escandallos.
3. **No se borra, se cancela.** `ALBARAN.estado = CANCELADO`. El plazo para modificar o cancelar se calcula con `creado_en`.
4. **Tipo de almacén como ENUM.** Son tres fijos (frío, seco, congelado); no hace falta una tabla.
5. **Rol como ENUM.** Hay cuatro perfiles fijos y los permisos se comprueban en la API.
6. **Historial genérico.** Una sola tabla para todas las operaciones (`entidad` + `entidad_id`).
7. **El precio está en la factura, no en el albarán.** Es de donde saldrá el precio de compra para el coste del escandallo.

## 7.5. Dudas abiertas (hay que preguntar al cliente)

| Duda | Afecta a |
|---|---|
| ¿Quién **da de alta** usuarios, proveedores, productos, escandallos y etiquetas? Los requisitos solo hablan de consultar y modificar. | Nuevo perfil o datos iniciales cargados |
| ¿Al registrar un albarán la mercancía **entra sola en el almacén** o se registra aparte? | `EXISTENCIA` |
| ¿De dónde sale el **precio de compra** para el coste del escandallo si aún no hay factura? | `DETALLE_FACTURA` / `PRODUCTO` |
| ¿Cuánto dura el **plazo** para modificar o cancelar (RF10)? | Regla de negocio |
| ¿Cómo es el **mecanismo de aprobación** de cambios pedidos por cocineros (RF48)? | Posible tabla `SOLICITUD_CAMBIO` |
| ¿Se quiere saber **qué lote concreto** se usó en cada producto elaborado? | Posible tabla `ETIQUETA_LOTE` |
| ¿Quién puede ver el **historial** (RF49)? ¿La nutricionista imprime? | Permisos |

### Entidades posibles (pendientes de confirmar)

```mermaid
erDiagram
    ESCANDALLO ||--o{ SOLICITUD_CAMBIO : "sobre"
    USUARIO ||--o{ SOLICITUD_CAMBIO : solicita
    ETIQUETA ||--o{ ETIQUETA_LOTE : usa
    EXISTENCIA ||--o{ ETIQUETA_LOTE : "se consume en"

    SOLICITUD_CAMBIO {
        int id PK
        int escandallo_id FK
        int solicitante_id FK
        text descripcion_cambio
        enum estado "PENDIENTE, APROBADA, RECHAZADA"
        int aprobado_jefe_id FK
        int aprobado_nutricionista_id FK
    }
    ETIQUETA_LOTE {
        int etiqueta_id PK, FK
        int existencia_id PK, FK
        decimal cantidad_usada
    }
```
