# Reglas de programación

## 🔄 Flujo de trabajo del proyecto

Para el desarrollo de la tienda online se utilizará un flujo de trabajo basado 
en GitHub con Forks, Branches y Pull Requests, con el objetivo de organizar el 
trabajo en equipo, evitar conflictos en el código y garantizar que todas las 
funcionalidades sean revisadas antes de integrarse al proyecto principal.

---

### 1. Repositorio principal
El proyecto tendrá un repositorio principal administrado por la arquitecta del 
proyecto. La rama `main` contendrá únicamente código estable y funcional del sistema.

> ⚠️ Ningún integrante del equipo podrá hacer cambios directamente en la rama `main`.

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

## ✅ Buenas Prácticas

### 🎮 Controladores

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
```php
// ✅ Correcto
public function show(): View { }

// ❌ Incorrecto
public function showProduct(): View { }
```

---

#### 9. No importar lo que no se utiliza
No debe haber ningún `use` que no esté siendo utilizado dentro del mismo archivo.

---

#### 10. No usar lógica reutilizable en controladores
No se debe definir lógica reutilizable en los controladores. Si es necesario, 
se deben usar clases de utilidades.