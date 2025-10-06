# Aprendiendo XML

Este repositorio contiene una serie de ejercicios diseñados para practicar y comprender los fundamentos de XML. A través de la creación de diversos documentos XML, se exploran conceptos como la estructura de elementos, atributos, anidamiento y la representación de datos.

## Enunciados clase 01

### Ejercicio 1. Información básica de una empresa

Crea un documento XML llamado `empresa.xml` con un elemento raíz `<empresa>`.
Dentro, incluye subelementos `<nombre>`, `<ubicacion>` y `<fundacion>`, con datos ficticios de una empresa
(por ejemplo, nombre “TechSoluciones”, ubicación “Madrid”, año de fundación “2010”).

### Ejercicio 2. Lista de departamentos

Crea un documento XML llamado `departamentos.xml` con una raíz `<departamentos>`.
Añade varios elementos `<departamento>`, cada uno con un atributo nombre.
Por ejemplo, departamentos “Administración”, “Ventas” y “Producción”.

### Ejercicio 3. Formula matematica

Crear un XML llamado `formula.xml` con una raíz `<formula>`.
Que contenga una `<descripción>` de una fórmula matemática: "`Si x < 10 & y > 5, el resultado es 'Alto'.`"

### Ejercicio 4. Lista de empleados

Escribe un XML llamado `empleados.xml` cuya raíz sea `<empleados>`.
Dentro, incluye elementos `<empleado>` con subelementos `<nombre>` y `<puesto>`.
Crea al menos tres empleados con nombres y cargos diferentes (por ejemplo “Mar\u00eda” – “Ingeniero”, “Juan” – “Analista”).

### Ejercicio 5.Producto individual

Crea un XML `producto.xml` con raíz `<producto>`.
En él, incluye subelementos `<nombre>`, `<descripcion>` y `<precio>`, representando un solo producto
(por ejemplo, “Raton Inalambrico” con su descripción y precio).

### Ejercicio 6.Stock de producto

Escribe un archivo `stock.xml` con raíz `<inventario>`.
Dentro, agrega varios `<item>`, cada uno con atributo codigo y subelementos `<nombre>` y `<cantidad>`.
Por ejemplo:

```xml
<item codigo="P100">
  <nombre>Teclado</nombre>
  <cantidad>50</cantidad>
</item>
```

### Ejercicio 7.Empresa con departamentos

Crea `empresa_departamentos.xml`.
La raíz debe ser `<empresa>` con un subelemento `<departamentos>` que a su vez contenga varios `<departamento>.`
Cada `<departamento>` puede tener atributos como nombre="Ventas", cada departamentro tiene que contener varios `<empleados>,` cada
uno con subelementos `<nombre>` y `<cargo>`

### Ejercicio 8. Factura (orden de compra)

Crea `factura.xml` con raíz `<factura>`. Debe contener subelementos `<numero>`, `<fecha>` y `<cliente>`.
Dentro de `<cliente>` coloca `<nombre>` y `<direccion>`.
Luego agrega `<detalles>` con varios `<item>`, cada uno con subelementos `<producto>`, `<cantidad>` y `<precioUnitario>`.

### Ejercicio 9. Tabla a XML. Imagina una tabla con columnas "Código, Nombre, Stock". Por ejemplo

| Código | Nombre     | Stock |
| ------ | ---------- | ----- |
| X01    | Producto A | 15    |
| X02    | Producto B | 0     |
| X03    | Producto C | 30    |

Transforma esta tabla en un XML `stock_tabla.xml` con raíz `<stock>` y un elemento `<producto>` por cada fila.
