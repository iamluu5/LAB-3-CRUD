<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## CRUD Rápido - Laboratorio de Desarrollo de Software VII  

### Autor  
Luisa De Gracia

### Profesora  
Irina Fong - Curso: Desarrollo de Software VII  

## Descripción del Laboratorio  
Este laboratorio consiste en el desarrollo de una aplicación web utilizando Laravel 12, enfocada en la implementación de un sistema CRUD (Create, Read, Update, Delete) para la gestión de productos. La aplicación permite registrar, visualizar, actualizar y eliminar productos almacenados en una base de datos, utilizando Blade para las vistas y Bootstrap para el diseño de la interfaz.

## Problemas Encontrados y Resueltos  

### 1. Error en la Conexión a la Base de Datos  
Durante la ejecución del proyecto, la aplicación no lograba conectarse correctamente a la base de datos debido a una configuración incorrecta en el archivo `.env`.  
**Solución:** Se verificaron y corrigieron los parámetros de conexión como DB_DATABASE, DB_USERNAME y DB_PASSWORD.

### 2. Rutas No Reconocidas  
Al intentar acceder a ciertas vistas, se generaban errores 404 debido a rutas mal definidas en el archivo `web.php`.  
**Solución:** Se reorganizaron las rutas utilizando resource controllers (`Route::resource`) para asegurar una correcta navegación entre las vistas.

### 3. Problemas al Mostrar Datos en la Vista  
Los productos no se mostraban en la tabla principal debido a un error en el paso de datos desde el controlador hacia la vista.  
**Solución:** Se corrigió el método `index()` en el controlador para enviar correctamente los datos mediante `compact()` o `with()`.

## Funcionalidades Implementadas  

### Creación de Producto  
Formulario que permite ingresar nuevos productos al sistema con sus respectivos atributos.
![Creación Producto](images/formulario_creacion.jpeg)
Mensaje de confirmación de producto creado.
![Creación Producto](images/creacion_producto.jpeg)

### Visualización de Productos  
Listado dinámico de productos almacenados en la base de datos.
![Visualización Producto](images/visualizacion_producto.jpeg)

### Edición de Producto  
Formulario que permite modificar la información de un producto existente.
![Edición Producto](images/formulario_act_producto.jpeg)
Mensaje de confirmación de producto actualizado correctamente.
![Edición Producto](images/act_producto.jpeg)

### Eliminación de Producto  
Opción para eliminar productos registrados en el sistema.
![Eliminación Producto](images/eliminacion_producto.jpeg)

## Tecnologías Utilizadas  
- PHP 8.2  
- Laravel 12  
- Blade  
- Bootstrap  
- MySQL  
- Node.js y NPM  

## Instalación y Uso  

```bash
# Instalar dependencias
composer install
npm install

# Configurar variables de entorno
cp .env.example .env
php artisan key:generate

# Ejecutar migraciones
php artisan migrate

# Iniciar servidor
php artisan serve

# Compilar assets (desarrollo)
npm run dev

# Compilar assets (producción)
npm run build