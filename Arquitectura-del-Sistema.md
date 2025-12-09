🏗️ 2. Arquitectura del Sistema

🧩 Arquitectura del Sistema

El sistema Ticketing-Tool está diseñado bajo una arquitectura simple, eficiente y fácil de mantener.

🔹 Componentes Principales
Frontend

PHP nativo

HTML5

CSS3

(Se considera Bootstrap/Tailwind en futuras versiones)

Backend

PHP 7.4+

Comunicación directa a MySQL

Base de Datos

Modelo básico:

Tabla clients

Tabla tickets

Tabla users (planeada)

🔹 Flujo del Sistema

El usuario accede al sistema.

Puede registrar clientes.

Puede crear tickets asociados a cada cliente.

La base de datos almacena la información.

El administrador puede gestionar tickets y clientes.

🔹 Diagrama Lógico (Texto)
Usuario → Interface PHP → Controladores PHP → Base de Datos MySQL → Respuesta a Usuario

🔹 Estructura de Archivos
/Ticketing-Tool
│── /assets
│── /css
│── /config
│    └── db.php
│── /views
│── index.php
│── clientes.php
│── tickets.php
│── README.md
