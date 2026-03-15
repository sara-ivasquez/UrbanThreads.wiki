# Guía de estilo de programación

## ¿Qué es Laravel Pint?

Laravel Pint es una herramienta de formateo de código basada en PHP-CS-Fixer que permite aplicar automáticamente estándares de codificación en proyectos desarrollados con Laravel y PHP.

Su objetivo es mantener un estilo de código consistente en todo el proyecto, facilitando la lectura, el mantenimiento y el trabajo en equipo.

---

##  ¿Cómo usarlo?

Laravel Pint se ejecuta desde la raíz del proyecto con los siguientes comandos.

#### Analizar el código sin modificarlo
Verifica si el código cumple con el estándar, pero no realiza cambios.
```bash
./vendor/bin/pint --test
```

#### Aplicar el formato automáticamente
Corrige automáticamente el formato del código para cumplir con los estándares definidos.
```bash
./vendor/bin/pint
```

#### Formatear archivos o carpetas específicas
```bash
./vendor/bin/pint ruta/al/archivo.php
./vendor/bin/pint ruta/a/la/carpeta
```

---

##  ¿Cuándo usarlo?

Todos los desarrolladores deben ejecutar Laravel Pint en su rama local **antes de crear un Pull Request**.

**Flujo recomendado:**

1. Realizar los cambios en la rama de funcionalidad.
2. Ejecutar Laravel Pint:
```bash
./vendor/bin/pint
```
3. Confirmar que no existan errores de formato.
4. Realizar commit de los cambios.
5. Crear el Pull Request.

---

## Importante

Es **obligatorio** que el código cumpla con los estándares definidos por Laravel Pint antes de enviarlo al repositorio.

Si el código no cumple con estos estándares:
- GitHub Actions detectará el error automáticamente.
- El Pull Request será **rechazado**.
- El desarrollador deberá corregir el formato antes de poder integrarlo al proyecto.