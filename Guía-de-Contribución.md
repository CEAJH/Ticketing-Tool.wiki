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
