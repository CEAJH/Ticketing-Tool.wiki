4. Configuración
🛠️ a. Configuración del producto

Archivo principal de configuración:

/config/db.php


Variables:

$host = "localhost";
$user = "admin";
$password = "password";
$database = "ticketing_db";

🔧 b. Configuración de requerimientos

Permitir permisos de lectura/escritura a carpetas /assets y /css

Verificar rutas relativas para evitar que el CSS no cargue en hosting

Configurar php.ini para permitir conexiones MySQL

📘 5. Uso
👤 a. Manual del Usuario Final
Funcionalidades:

Crear Cliente: formulario básico

Crear Ticket: elegir cliente, escribir solicitud

Ver Tickets: lista general con fecha, descripción y estatus

Flujo básico:

Iniciar sesión (si aplica)

Seleccionar Registrar Cliente

Registrar ticket asociado

Ver historial de servicios

👨‍💻 b. Manual del Administrador

Funciones:

Crear / editar / eliminar clientes

Administrar tickets

Restaurar base de datos

Validar funcionamiento en hosting

Actualizar versión desde GitHub