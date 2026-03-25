## Funcionalidades Interesantes de Urban Threads

### 1. Búsqueda de productos por nombre
Permite al usuario buscar productos por nombre desde el listado de la tienda, filtrando en tiempo real los resultados que coincidan con el texto ingresado.

**Ubicación en el código:**
- Vista: `resources/views/product/index.blade.php`
- Controlador: `app/Http/Controllers/ProductController.php` 

---

### 2. Carrito de compras
Sistema de carrito basado en sesiones de Laravel que permite agregar productos con su cantidad, visualizar el total a pagar y confirmar la compra. Al confirmar, se descuenta el budget del usuario, se reduce el stock y se genera una orden con todos los items.

**Ubicación en el código:**
- Vista: `resources/views/cart/index.blade.php`
- Controlador: `app/Http/Controllers/CartController.php` 
- Lógica de compra: `app/Utils/Purchase.php` 

---

### 3. Reporte de reseñas en el admin
El administrador puede visualizar estadísticas de reseñas agrupadas por producto, incluyendo total de reseñas, promedio, calificación mínima y máxima de cada producto.

**Ubicación en el código:**
- Vista: `resources/views/admin/review/index.blade.php`
- Controlador: `app/Http/Controllers/Admin/ReviewController.php` 
- Modelo: `app/Models/Review.php` 

---

### 4. Sistema de budget
Cada usuario registrado cuenta con un presupuesto disponible que se descuenta automáticamente al confirmar una compra desde el carrito. Si el presupuesto es insuficiente, el sistema muestra un mensaje de error indicando el saldo disponible y el total requerido.

**Ubicación en el código:**
- Controlador: `app/Http/Controllers/CartController.php` 
- Lógica: `app/Utils/Purchase.php` 
- Modelo: `app/Models/User.php` 