# 🤝 Guía de Contribución – Ticketing-Tool

Gracias por tu interés en contribuir al proyecto **Ticketing-Tool**.  
Este documento describe el proceso, reglas y mejores prácticas para colaborar de manera eficiente.

---

# 📌 1. Requisitos Previos

Antes de empezar, asegúrate de tener instalado:

- Git (última versión)
- PHP 7.4+
- MySQL 5.7+
- Servidor local: XAMPP / WAMP / MAMP
- Editor recomendado: VSCode o PHPStorm

También revisa:

- README.md
- Wiki del proyecto
- Arquitectura del sistema

---

# 🌿 2. Convenciones de Ramas (Branching Model)

Usamos el siguiente modelo:

| Rama | Descripción |
|------|-------------|
| `main` | Código estable y listo para producción. |
| `develop` | Integración de nuevas funciones antes de pasar a producción. |
| `feature/nombre` | Desarrollo de nuevas funcionalidades. |
| `fix/nombre` | Correcciones de errores. |

📌 **Regla clave:** Nunca hagas commits directamente a `main`.

---

# 🧩 3. Cómo Contribuir Paso a Paso

## 🔹 3.1 Clonar el repositorio

```bash
git clone https://github.com/CEAJH/Ticketing-Tool.git
cd Ticketing-Tool

🔹 3.2 Crear un nuevo branch

Para nuevas funciones:

git checkout -b feature/nueva-funcionalidad


Para correcciones:

git checkout -b fix/correccion

🔹 3.3 Realizar cambios en el código

Mantén el orden y la estructura del proyecto.

Sigue los estándares de estilo.

Prueba tus cambios antes de hacer commit.

🔹 3.4 Agregar cambios
git add .

🔹 3.5 Hacer commits con mensajes profesionales

Formato recomendado:

tipo: descripción breve


Tipos permitidos:

Tipo	Uso
feat	Nueva funcionalidad
fix	Correcciones
docs	Documentación
refactor	Reestructuración
style	Formato (identación, espacios)
test	Pruebas

Ejemplos:

git commit -m "feat: agregar módulo de clientes"
git commit -m "fix: corregir error en conexión MySQL"
git commit -m "docs: actualizar guía de instalación"

🔹 3.6 Subir cambios al repositorio
git push origin feature/nueva-funcionalidad

📬 4. Crear un Pull Request (PR)

Ir a GitHub → Pull Requests

Clic en New Pull Request

Seleccionar:

from: tu rama (feature/...)
to: develop


Escribe un título claro:

feat: nuevo formulario para tickets


Incluye una descripción:

Qué se hizo

Por qué

Evidencias (capturas si aplica)

Cómo probarlo

Enviar PR.

🕵️‍♂️ 5. Revisión y Merge

El administrador revisará:

Estilo del código

Funcionamiento

Que no se rompa la app

Que siga la arquitectura

Si se aprueba:

Se hace merge a develop

En la siguiente release se pasa a main

Si requiere cambios:

Se solicitarán ajustes en el PR

🧹 6. Limpieza de ramas (opcional después del merge)
git branch -d feature/nueva-funcionalidad

📝 7. Estándares de Código
Para PHP

Usar camelCase en variables y funciones

Identación de 4 espacios

Evitar duplicar código

No dejar debug (var_dump, echo) en producción

Crear funciones reutilizables

Para HTML/CSS

Etiquetas en minúsculas

Evitar estilos inline

Mantener archivos organizados

🧪 8. Pruebas que deben realizarse antes de un PR

Crear cliente funciona

Crear ticket funciona

Listado de tickets funciona

No hay errores en consola

No hay warnings de PHP

Conexión MySQL estable

CSS carga correctamente

No rompe funcionalidades existentes

🙋 9. Preguntas Frecuentes (FAQ)
❓ ¿Puedo trabajar directamente en develop?

No. Siempre usa un branch nuevo.

❓ ¿Puedo enviar cambios sin PR?

No. Todos los cambios deben pasar por PR.

❓ ¿Qué pasa si mi PR tiene errores?

El administrador pedirá correcciones.

🏁 10. Resumen del flujo de contribución
1. git clone
2. git checkout -b feature/nueva-funcion
3. Editar código
4. git add .
5. git commit -m "feat: descripción clara"
6. git push origin feature/nueva-funcion
7. Crear Pull Request hacia develop
8. Esperar revisión y merge