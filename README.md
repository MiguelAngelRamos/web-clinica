# Sistema Clínico Web

Este proyecto es una aplicación web sencilla para la gestión clínica, diseñada para médicos. Permite el acceso mediante un formulario de login y el registro de fichas clínicas de pacientes.

## Estructura del Proyecto

- `index.html`: Página principal con formulario de ingreso para médicos.
- `ficha.html`: Página para registrar la ficha clínica de un paciente.
- `js/validation.js`: Script de validación para los formularios de login y ficha clínica.

## ¿Cómo funciona?

### 1. Login de Médico
- Accede a `index.html`.
- Ingresa el usuario y contraseña (por defecto: **doctor** / **password**).
- Si las credenciales son correctas, se redirige a la página de ficha clínica (`ficha.html`).
- Si son incorrectas, se muestra un mensaje de error.

### 2. Registro de Ficha Clínica
- En `ficha.html`, completa los datos del paciente:
  - Nombre completo
  - Diagnóstico
  - Edad
  - Tratamiento
- El formulario valida que todos los campos estén completos.
- Si el paciente es menor de 12 años, el diagnóstico debe ser "Pediátrico".
- Al guardar, se muestra un mensaje de éxito y el formulario se reinicia.

## ¿Cómo interactuar?

1. Abre `index.html` en tu navegador.
2. Ingresa las credenciales de ejemplo.
3. Completa y guarda la ficha clínica en la siguiente página.

## Tecnologías utilizadas
- HTML5
- Bootstrap 5
- JavaScript

## Notas
- No hay almacenamiento de datos; la validación y navegación son locales.
- El sistema es solo demostrativo y no almacena información real.

---
**Desarrollado para fines educativos.**
