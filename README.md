# Sistema de Gestión de Gimnasio

Sistema web para la administración de un gimnasio desarrollado en PHP.

## Características

- Gestión de socios
- Control de asistencia
- Administración de planes y suscripciones
- Control de caja (ingresos y gastos)
- Generación de carnets con QR
- Seguimiento de progreso de socios
- Sistema de usuarios con roles

## Requisitos

- PHP 7.4 o superior
- MySQL 5.7 o superior
- Servidor web (Apache/Nginx) o PHP built-in server

## Instalación

1. Clona el repositorio
2. Importa el archivo `bk_basededatos.sql` en tu base de datos MySQL
3. Configura la conexión a la base de datos en `app/config/Database.php`
4. Configura tu servidor web para que apunte al directorio `public/`

### Usando el servidor PHP integrado

```bash
php -S localhost:8000 -t public
```

## Estructura del Proyecto

```
gym-system/
├── app/
│   ├── config/         # Configuración de la base de datos
│   ├── controllers/    # Controladores de la aplicación
│   ├── models/         # Modelos de datos
│   ├── views/          # Vistas (interfaz de usuario)
│   └── lib/            # Librerías (FPDF, QR Code)
├── public/             # Directorio público (punto de entrada)
│   ├── css/
│   ├── js/
│   └── img/
└── bk_basededatos.sql  # Script de base de datos
```

## Uso

Accede al sistema a través del navegador web y utiliza las credenciales configuradas en la base de datos.

## Licencia

Este proyecto es para fines educativos.
