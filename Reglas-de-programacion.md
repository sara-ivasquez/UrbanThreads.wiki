
##  Flujo de trabajo del proyecto

Para el desarrollo de la tienda online se utilizará un flujo de trabajo basado 
en GitHub con Forks, Branches y Pull Requests, con el objetivo de organizar el 
trabajo en equipo, evitar conflictos en el código y garantizar que todas las 
funcionalidades sean revisadas antes de integrarse al proyecto principal.

---

### 1. Repositorio principal
El proyecto tendrá un repositorio principal administrado por la arquitecta del 
proyecto. La rama `main` contendrá únicamente código estable y funcional del sistema.

>  Ningún integrante del equipo podrá hacer cambios directamente en la rama `main`.

---

### 2. Fork del repositorio
Cada integrante del equipo deberá realizar un fork del repositorio principal 
hacia su propia cuenta de GitHub. Esto permitirá que cada desarrollador tenga 
una copia del proyecto en la cual pueda trabajar sin afectar directamente el 
repositorio principal.

---

### 3. Creación de ramas para funcionalidades
Antes de comenzar a desarrollar una tarea, cada integrante deberá crear una 
rama nueva en su fork. El nombre de la rama debe representar la funcionalidad 
que se está desarrollando.

**Ejemplos:**
- `feature-login`
- `feature-registro-usuario`
---

### 4. Desarrollo de la funcionalidad
Cada desarrollador trabajará en su rama de funcionalidad, realizando los cambios 
necesarios y haciendo commits frecuentes para registrar el progreso del trabajo.
Cuando la funcionalidad esté terminada y funcionando correctamente, el 
desarrollador podrá proceder a solicitar la integración de su trabajo al 
proyecto principal.

---

### 5. Creación de Pull Request
Una vez finalizado el desarrollo, el desarrollador deberá crear un Pull Request 
(PR) desde su rama hacia la rama `main` del repositorio principal.

**El Pull Request deberá incluir:**
- Descripción de la funcionalidad implementada
- Cambios realizados
- Posibles observaciones

---

### 6. Revisión del código
La arquitecta del proyecto será la encargada de revisar el Pull Request.

**Durante la revisión se verificará:**
- Que el código funcione correctamente
- Que cumpla con la estructura del proyecto
- Que no genere conflictos con otras funcionalidades

> Si se encuentran problemas, se solicitarán correcciones antes de aceptar el Pull Request.

---

### 7. Integración al proyecto
Si el código cumple con los requisitos y pasa la revisión, el Pull Request será 
aprobado y fusionado (**merge**) con la rama `main`.

### Estándares de Código
-Todo el código subido debe cumplir con el estándar de Laravel Pint.

-Si el código no cumple con este estándar, GitHub Actions bloqueará la subida y devolverá un error.

-Asegúrate de ejecutar Laravel Pint localmente antes de subir tus cambios para evitar inconvenientes.
### Backlog y Asignaciones
Cada desarrollador tendrá asignadas las funcionalidades que debe implementar en el Backlog del Proyecto.

---

## Buenas Prácticas

### Controladores

#### 1. Tipado de funciones
Todas las funciones del controlador deben tener definidos los tipados de las 
variables de entrada y salida.
```php
public function show(int $id): View
{
    // Lógica de la función
}
```

---

#### 2. Paso de datos a vistas
Para pasar datos a una vista se debe usar un arreglo asociativo llamado 
`viewData` y retornarlo con el método `with`.
```php
$viewData = [];
$viewData['field'] = 'data';

return view('view.name')->with('viewData', $viewData);
```

---

#### 3. Tipado de respuestas específicas
Para tipar la salida de una ruta se debe importar en la cabecera y luego en el tipado de salida se debe indicar el RedirectResponse.
```php
use Illuminate\Http\RedirectResponse;

public function redirect(): RedirectResponse
{
    return redirect()->route('route.name');
}
```

---

#### 4. Responsabilidad del controlador
El controlador debe funcionar únicamente como intermediario entre la vista y 
los demás Aplicaciones. Consultas MySQL o verificación de datos no deben 
hacerse directamente en el controlador; deben llamarse desde el controlador y implementarse en modelos o requests.

---

#### 5. Llamado estándar de vistas
La forma estándar para llamar una vista es:
```php
return view('view.name');
```

---

#### 6. No dejar echo ni dd() en version final
No debe haber `echo` ni `dd()` en los métodos de los controladores al momento de hacer un Pull Request.

---

#### 7. Nombramiento de variables
El nombramiento de variables debe seguir el formato **camelCase**.
```php
$productName = 'Laptop';
$userAge = 30;
```

---

#### 8. Evitar repetición de nombres en funciones
Las funciones dentro de un controlador no deben repetir el nombre de la clase.

<span style="color:green"><strong>Correcto</strong></span>
```php
public function show(): View { }
```
<span style="color:red"><strong>Incorrecto</strong></span>
```php
public function showProduct(): View { }
```

---

#### 9. No importar lo que no se utiliza
No debe haber ningún `use` que no esté siendo utilizado dentro del mismo archivo.

---

#### 10. No usar lógica reutilizable en controladores
No se debe definir lógica reutilizable en los controladores. Si es necesario, 
se deben usar clases de utilidades.

---

###  Modelos

#### 1. Relación con tablas
Todas las tablas en la base de datos deben tener un modelo relacionado que represente su estructura y lógica.

---

#### 2. Seeders y Factories
Cada modelo debe tener un seeder o factory relacionado para facilitar la generación de datos de prueba.
```php
// database/factories/ProductFactory.php
class ProductFactory extends Factory
{
    protected $model = Product::class;

    public function definition()
    {
        return [
            'title' => $this->faker->sentence,
            'description' => $this->faker->paragraph,
            'price' => $this->faker->randomFloat(2, 10, 1000),
        ];
    }
}
```

---

#### 3. Documentación de atributos
Al inicio de cada clase modelo se debe incluir un comentario que describa todos los atributos, separando primitivos y no primitivos con un espacio.
```php
/**
 * PRODUCT ATTRIBUTES
 * $this->attributes['id'] - int - contiene la clave primaria del producto
 * $this->attributes['title'] - string - contiene el título del producto
 * $this->attributes['description'] - string - contiene la descripción del producto
 * $this->attributes['created_at'] - timestamp - contiene la fecha de creación
 * $this->attributes['updated_at'] - timestamp - contiene la fecha de actualización
 *
 * $this->orders - Order[] - contiene las órdenes asociadas
 * $this->reviews - Review[] - contiene las reseñas asociadas
 */
```

---

#### 4. Uso de `$fillable`
El modelo debe contar con `protected $fillable` para definir los campos asignables masivamente.
```php
protected $fillable = [
    'title',
    'description',
];
```

---

#### 5. Funciones GET y SET
Todos los atributos del modelo deben contar con un getter y setter, excepto los que se asignan automáticamente en la base de datos como `id`.
```php
public function getTitle(): string
{
    return $this->attributes['title'];
}

public function setTitle(string $title): void
{
    $this->attributes['title'] = $title;
}
```

---

#### 6. Getters para timestamps
Se deben crear getters para `created_at` y `updated_at`.
```php
public function getCreatedAt(): string
{
    return $this->attributes['created_at'];
}

public function getUpdatedAt(): string
{
    return $this->attributes['updated_at'];
}
```

---

#### 7. Relaciones entre modelos
Si el modelo está relacionado con otros, se deben implementar las funciones `hasMany` y `belongsTo` con su tipado correspondiente, además de getters y setters para cada relación.
```php
// Definición de relaciones
public function reviews(): HasMany
{
    return $this->hasMany(Review::class);
}

public function category(): BelongsTo
{
    return $this->belongsTo(Category::class);
}

// Getters y setters de relaciones
public function getReviews(): Collection
{
    return $this->reviews;
}

public function setReviews(Collection $reviews): void
{
    $this->reviews = $reviews;
}

public function getCategory(): Category
{
    return $this->category;
}

public function setCategory(Category $category): void
{
    $this->category = $category;
}
```

---

#### 8. Uso de getters y setters
Todos los accesos a atributos de un modelo deben realizarse mediante getters y setters en cualquier parte del proyecto.

<span style="color:green"><strong>Correcto</strong></span>
```php

$productName = $product->getTitle();
```
<span style="color:red"><strong>Incorrecto</strong></span>
```php
$productName = $product->title;
```

---

#### 9. Nombramiento de variables
El nombramiento de variables debe seguir el formato **camelCase**.
```php
$productName = 'Laptop';
$userAge = 25;
```

---

#### 10. No importar lo que no se utiliza
No debe haber ningún `use` que no esté siendo utilizado dentro del mismo archivo.

---

### Rutas

#### 1. Formato de rutas
Las rutas deben seguir el formato string para definir el controlador y el método.
```php
Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');
```

---

#### 2. Evitar repetición de código
Para evitar repetir código, se recomienda almacenar en una variable string la parte de la ruta que se repita en varias rutas. Ejemplo:
```php
$homeControllerRoute = 'App\Http\Controllers\HomeController';
Route::get('/', $homeControllerRoute . '@index')->name('home.index');
```

---

#### 3. Responsabilidad del archivo de rutas
El archivo de rutas solo debe encargarse del nombramiento de la ruta y siempre debe apuntar a un controlador.

>  No debe realizar funciones adicionales como pasar variables o ejecutar lógica.

---

#### 4. Rutas para eliminación
Las rutas que lleven a un controlador con la función de eliminar deben usar el método `delete`.
```php
Route::delete('/delete/{id}', 'App\Http\Controllers\ProductController@delete')->name('product.delete');
```

---

#### 5. Rutas para formularios
Las rutas que vengan de formularios deben usar el método `post`.
```php
Route::post('/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
```

---

#### 6. No importar lo que no se utiliza
No debe haber ningún `use` que no esté siendo utilizado dentro del mismo archivo.

---

### Vistas

#### 1. Formato de las vistas
Todas las vistas deben estar en formato `.blade.php`.
```
resources/views/home.blade.php
```

---

#### 2. Extensión del layout
- Las vistas en la carpeta principal `views` deben extender de `layouts.app`. (excepto las que están en admin, partials y layouts)
- Las vistas en la carpeta `admin` deben extender de `layouts.admin`.
```php
@extends('layouts.app')

@section('content')
    <!-- Contenido de la vista -->
@endsection
```

---

#### 3. Evitar lógica en las vistas
- No se debe usar PHP (consultas MySQL o lógica compleja) dentro de las vistas.
- No abrir ni cerrar etiquetas PHP directamente en las vistas.

> Toda lógica debe manejarse en controladores, servicios o repositorios.

---

#### 4. Localización de textos
No se debe "quemar" texto directamente en las vistas. En su lugar, se debe utilizar el sistema de localización de Laravel.
Los mensajes deben definirse en los archivos de idioma dentro de resources/lang.
Para llamar un mensaje en una vista Blade, se usa la función __().
```php
<p>{{ __('messages.userCreated') }}</p>
```

Ejemplo de archivo de idioma:
```php
// resources/lang/es/messages.php
return [
    'userCreated' => 'Usuario creado exitosamente',
];
```

> Excepción: no es necesario usar localización para información extraída de variables u objetos.

---

#### 5. Indentación en HTML
El código HTML en las vistas debe usar una indentación de cuatro espacios.
```html
<div>
    <p>{{ __('messages.welcome') }}</p>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
</div>
```

---

#### 6. Nombramiento de carpetas y archivos
Las carpetas y archivos en `resources/views` deben nombrarse en **singular** y en **minúsculas**.
```
resources/views/product/show.blade.php
```

---

#### 7. Evitar repetición de nombres
Los archivos dentro de carpetas de vistas no deben repetir el nombre de la carpeta.

<span style="color:green"><strong>Correcto</strong></span>
```
 resources/views/product/add.blade.php
```
<span style="color:red"><strong>Incorrecto</strong></span>
```
 resources/views/product/addProduct.blade.php
```

---

#### 8. No importar lo que no se utiliza
No debe haber ningún `use` que no esté siendo utilizado dentro del mismo archivo.

---

### Reglas para archivos

#### 1. Nombramiento de archivos para controladores y factories
Los archivos de controladores y factories deben nombrarse con la primera letra en mayúscula, haciendo referencia al modelo o componente.
```
app/Http/Controllers/ProductController.php
database/factories/UserFactory.php
```