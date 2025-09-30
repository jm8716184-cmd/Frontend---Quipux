Administración de Estudiantes

Este proyecto es una interfaz web sencilla para la gestión de estudiantes. Está desarrollado en HTML5 con estilos a través de TailwindCSS (usando CDN) y simula un pequeño sistema donde se pueden:

- Filtrar estudiantes (`index.html`).
- Crear, ver o editar información detallada de un estudiante (`estudiante.html`).
- Visualizar tablas con registros.
- Abrir un modal de confirmación para eliminar estudiantes.

---

Estructura del Proyecto

├── index.html # Página principal con filtros, tabla de resultados y modal de eliminación
├── estudiante.html # Formulario para registrar/editar información de un estudiante
├── tailwind.config.js # Configuración mínima para habilitar autocompletado en el editor
├── img/ # Carpeta de íconos y logotipos usados en la interfaz


---

Tecnologías Utilizadas

- HTML5 → estructura del contenido.
- TailwindCSS (CDN) → estilos responsivos y utilitarios.
- JavaScript → lógica básica para modales (abrir/cerrar).
- Flexbox y Grid → organización de los componentes.

---

Descripción de los archivos principales

 `index.html`
- Contiene el menú lateral de navegación.
- Un formulario de filtros (grado, grupo, identificación, estudiante).
- Una tabla de resultados con acciones (ver y eliminar).
- Un modal de confirmación para eliminar un estudiante.
- Paginación al final de la tabla.

 `estudiante.html`
- Página con un formulario completo de registro (código, identificación, nombres, apellidos, sexo, fecha de nacimiento, contacto, dirección, grado, grupo).
- Una tabla de cursos realizados por el estudiante.
- Botones de acción (Guardar y Cancelar) al final.

 `tailwind.config.js`
Este archivo no se utiliza para compilar Tailwind localmente, sino únicamente para que el editor proporcione autocompletado de clases.  
Un ejemplo básico de configuración es:

```js

// tailwind.config.js
module.exports = {
  content: ["./*.html"], // Archivos donde se usarán clases de Tailwind
  theme: {
    extend: {},
  },
  plugins: [],
}
