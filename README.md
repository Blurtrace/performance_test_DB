# performance_test_DB

# Sistema de Gestión de Inventario y Movimientos 📦

Este repositorio contiene el script SQL para el diseño, creación e inserción de datos de un modelo de base de datos relacional en **MySQL**. El sistema simula el flujo operativo de una cadena de bodegas, controlando las existencias de productos por categorías, compras a proveedores y movimientos de inventario.

## 🛠️ Requisitos Técnicos
* **Motor de Base de Datos:** MySQL 8.0 o superior (compatible con MariaDB).
* **Motor de Almacenamiento:** InnoDB (requerido para el soporte de restricciones de llave foránea).

---

## 📐 Modelo de Base de Datos (Estructura)

La base de datos se denomina `_jandy_peña_micaela` y está compuesta por las siguientes **9 tablas**:

1. **Riwi_City**: Registra las ciudades operativas identificadas por su código postal único.
2. **Riwi_Supplier**: Almacena la información legal de los proveedores utilizando su NIT como llave primaria.
3. **Riwi_City_Supplier**: Tabla intermedia que asocia los proveedores con las ciudades en las que operan.
4. **Riwi_Warehouse**: Controla las diferentes bodegas o centros logísticos vinculados a una ciudad.
5. **Riwi_Category**: Clasifica los productos por familias (Herramientas, Consumibles, etc.).
6. **Riwi_Product**: Catálogo maestro de productos con su respectivo código de barras, precio unitario y categoría.
7. **Riwi_Warehouse_Product**: Tabla de rotura que vincula qué productos están disponibles en qué bodegas específicas.
8. **Riwi_Purchase**: Historial de órdenes de compra generadas (`PO-XXXX`), asociando cantidades, productos y proveedores.
9. **Riwi_Movement**: Bitácora de transacciones de inventario en tiempo real que clasifica las operaciones como entradas (`IN`) o salidas (`OUT`).

---

## 🗂️ Orden de Ejecución e Inserción

Para garantizar la integridad referencial y evitar errores de claves foráneas (`FOREIGN KEY constraints`), las consultas deben ejecutarse estrictamente en el siguiente orden secuencial:

### 1. Inicialización del Entorno
```sql
CREATE DATABASE _jandy_peña_micaela;
USE _jandy_peña_micaela;
```

### 2. Creación de Tablas Base
* Se ejecutan las tablas que no dependen de ninguna otra entidad:
  * `Riwi_City`
  * `Riwi_Supplier`
  * `Riwi_Category`

### 3. Creación de Tablas Dependientes e Intermedias
* Se instancian las tablas con llaves foráneas asignadas:
  * `Riwi_Warehouse` (Depende de City)
  * `Riwi_City_Supplier` (Depende de City y Supplier)
  * `Riwi_Product` (Depende de Category)
  * `Riwi_Warehouse_Product` (Depende de Warehouse y Product)
  * `Riwi_Purchase` (Depende de Product y Supplier)
  * `Riwi_Movement` (Depende de Product)

### 4. Población de Datos (`INSERT INTO`)
El script incluye un set de datos de prueba preconfigurado que da de alta:
* **3** Ciudades principales de la región Caribe Colombiana.
* **3** Bodegas de distribución.
* **5** Categorías de insumos operativos.
* **5** Productos maestros indexados.
* **3** Proveedores con NIT válido.
* **17** Órdenes de compra registradas.
* **19** Movimientos históricos de stock.

---

## 🚀 Instrucciones de Despliegue

1. Abre tu cliente SQL favorito (MySQL Workbench, DBeaver, o la terminal de comandos).
2. Conéctate a tu servidor local o remoto.
3. Copia el contenido íntegro del archivo de scripts adjunto.
4. Ejecuta el script completo en bloque.
5. Verifica la correcta inserción ejecutando la siguiente consulta de prueba:

```sql
SELECT m.id, w.warehouse_name, p.product_name, m.movement_type, m.movement_date 
FROM Riwi_Movement m
INNER JOIN Riwi_Product p ON m.fk_product_id = p.id
INNER JOIN Riwi_Warehouse_Product wp ON p.bar_code = wp.fk_product_bar_code
INNER JOIN Riwi_Warehouse w ON wp.fk_warehouse_id = w.id;
```
