## Entregable 1
### 1. Logo equipo 

<img width="175" height="175" alt="image" src="https://github.com/user-attachments/assets/b710b9ff-38cb-4a7b-af98-85285a8d538a" />

### 2.	Modelo verbal definitivo 

El proyecto consiste en desarrollar una tienda virtual de muebles y artículos de decoración para el hogar utilizando Laravel y arquitectura MVC. La aplicación permitirá explorar productos por categorías y ambientes, comparar productos, gestionar un carrito de compras, realizar pedidos y pagos simulados, guardar productos en una wishlist y publicar reseñas.

Los actores principales serán el cliente, que podrá explorar y comprar productos, y el administrador, encargado de gestionar el catálogo, las categorías, el inventario y los pedidos desde un panel administrativo independiente.

El proyecto busca ofrecer una experiencia especializada en muebles y decoración, incorporando funcionalidades como recomendaciones por ambiente, comparación de productos y guías de medidas, facilitando tanto la compra para el cliente como la administración de la tienda. 

### 3.	Diagrama de clases 

<img width="446" height="307" alt="image" src="https://github.com/user-attachments/assets/d5448143-0ea1-4732-b4d2-feb0f88c384c" />

### 4.	Diagrama de arquitectura 

<img width="362" height="249" alt="image" src="https://github.com/user-attachments/assets/ea7d79ed-37dd-44b9-a181-9f704c3b6516" />


---

## Funcionalidades interesantes
### 1. Búsqueda de productos

Permite al usuario buscar productos por su nombre para encontrar rápidamente el mueble o artículo de decoración que necesita.

**Archivos de implementación:**
- `app/Http/Controllers/ProductoController.php` — Línea: pendiente
- `resources/views/productos/index.blade.php` — Línea: pendiente

### 2. Comparación de productos

Permite seleccionar entre 2 y 3 productos de una misma categoría para comparar sus características y facilitar la elección del usuario.

**Archivos de implementación:**
- `app/Http/Controllers/ProductoController.php` — Línea: pendiente
- `resources/views/productos/comparar.blade.php` — Línea: pendiente

### 3. Productos destacados

Permite mostrar productos destacados de la tienda para facilitar que los usuarios encuentren productos relevantes.

**Archivos de implementación:**
- `app/Http/Controllers/ProductoController.php` — Línea: pendiente
- `resources/views/productos/destacados.blade.php` — Línea: pendiente

### 4. Recomendaciones por ambiente

Permite explorar productos según el espacio del hogar al que pertenecen, como sala, comedor o habitación.

**Archivos de implementación:**
- `app/Http/Controllers/AmbienteController.php` — Línea: pendiente
- `resources/views/ambientes/index.blade.php` — Línea: pendiente

---
## Buenas practicas 
### Patron MVC con controladores delgados 
Los controladores reciben la petición del usuario y se encarga de devolver la vista correspondiente. La lógica de negocio está en los modelos calcularTotal, estaDisponible y esAdmin. 

### Rutas ordenadas 
Todas las rutas apuntan a un controlador, tienen un nombre y están agrupadas según el recurso al que pertenecen.  Desde las vistas usamos route para acceder a ellas en vez de escribir las URL directamente. 

### Migraciones y seeders
Para la base de datos usamos solo migraciones y seeders. Nunca modificamos una migración existente sino que creábamos tablas nuevas si había que cambiar algún dato. Los datos que usamos para hacer pruebas se generaban a través de los seeders. 

### eager loading (with())
Buscamos que las consultas fueran eficientes entonces usamos eager loading que permite cagar relaciones  de manera más eficiente. Las operaciones como promedios y sumas se hicieron directamente en la base de datos. 

### @csrf y middleware
Para tener una buena seguridad válida la fosas las entradas que proporciona el usuario, usamos @csrf para proteger los formularios y las contraseñas. Usamos middleware para proteger el panel de administración.

### Secciones separadas 
Tambien separamos las secciones del sistema porque la tienda y el panel de administración tienen controladores y layouts diferentes entonces cada parte del proyecto tiene sus propias responsabilidades y no mezclamos la lógica de administración con la de la tienda. 

### Estilo uniforme
Por último mantenemos un estilo uniforme en todo el proyecto. Usamos laravel pint para formatear el código, nombramos variables, funciones y clases, declaramos los tipos de retorno de las funciones y usamos blade con layouts para evitar repetir código en las vistas.

---

## Pantallazos

### 1. Página de inicio
Página principal de la tienda, desde la cual el usuario puede acceder al catálogo, realizar búsquedas y explorar los productos disponibles.

<img width="1341" height="628" alt="image" src="https://github.com/user-attachments/assets/85941ee9-59ee-487c-890f-fe4ef5d8f15b" />


### 2. Catálogo de productos
Sección donde el usuario puede visualizar los productos disponibles, realizar búsquedas, comparaciones entre prudctos de la misma categoría y seleccionar productos para comparar.

<img width="1343" height="629" alt="image" src="https://github.com/user-attachments/assets/5cc0b5f9-50c7-475c-bd20-e81824eb4c33" />


### 3. Ambientes
Sección donde el usuario puede explorar los productos de acuerdo con los diferentes espacios del hogar, como sala, comedor o habitación.

<img width="1360" height="630" alt="image" src="https://github.com/user-attachments/assets/95307157-154a-482f-92d2-be66fbc58f45" />





