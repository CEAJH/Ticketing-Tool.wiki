3. Instalación
🧑‍💻 a. Instalar ambiente de desarrollo

Instalar XAMPP, WAMP o servidor Apache local.

Clonar el repositorio:

git clone https://github.com/CEAJH/Ticketing-Tool.git


Mover carpeta al directorio htdocs o equivalente.

Crear base de datos en phpMyAdmin:

ticketing_db


Importar archivo .sql proporcionado.

Configurar conexión en:

/config/db.php

🧪 b. Ejecutar pruebas manualmente

Abrir el navegador en:

http://localhost/Ticketing-Tool


Probar:

Crear cliente

Crear ticket

Consultar lista de tickets

Validar que la base de datos guarda correctamente

🚀 c. Implementar en producción (hosting o nube)
En Hosting (OrangeHost)

Subir archivos vía FTP.

Crear base de datos desde el panel.

Actualizar credenciales en /config/db.php.

Asignar dominio:

cjitsolutionswebdesign.com


Verificar rutas absolutas del CSS para que carguen correctamente.

En Nube (Heroku) – si lo piden como ejemplo

Crear app en Heroku.

Agregar Heroku MySQL add-on.

Subir proyecto vía Git.

Configurar variables de entorno.