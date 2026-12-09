<div align="center">

# 🧩 CRM de Clientes

### Interfaz web para organizar y administrar contactos

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**Proyecto frontend para consultar, registrar, editar y eliminar clientes a través de una API REST.**

</div>

---

## Descripción

CRM de Clientes es una aplicación React para administrar registros de clientes desde una interfaz sencilla. El frontend consume un servicio REST configurable mediante la variable de entorno `VITE_API_URL`.

El repositorio incluye un archivo `db.json` con registros de ejemplo que puede utilizarse con JSON Server durante el desarrollo.

## Funcionalidades

- Listado y consulta de clientes.
- Alta de nuevos registros.
- Edición de datos existentes.
- Eliminación de clientes.
- Navegación entre las vistas principales.
- Validaciones de formularios y mensajes de error.

## Tecnologías

- **React 18:** interfaz de usuario.
- **Vite 6:** desarrollo y compilación.
- **React Router:** navegación.
- **Tailwind CSS:** estilos.
- **JSON Server:** opción para exponer `db.json` como API REST local.

## 🚀 Instalación

### Requisitos

- Node.js 18 o superior.
- npm.

### 1. Clonar e instalar

~~~bash
git clone https://github.com/KevPatterson/CRM-en-React.git
cd CRM-en-React
npm install
~~~

### 2. Iniciar la API local de ejemplo

En una terminal:

~~~bash
npx json-server --watch db.json --port 3000
~~~

JSON Server expone la colección `clientes` en:

~~~text
http://localhost:3000/clientes
~~~

### 3. Configurar el frontend

Crea un archivo `.env` en la raíz:

~~~env
VITE_API_URL=http://localhost:3000/clientes
~~~

### 4. Iniciar React

En otra terminal:

~~~bash
npm run dev
~~~

Abre la dirección local indicada por Vite (normalmente `http://localhost:5173`).

### Scripts disponibles

~~~bash
npm run dev      # Servidor de desarrollo
npm run build    # Compilación de producción
npm run preview  # Vista previa del build
npm run lint     # Revisión con ESLint
~~~

## Configuración de la API

`VITE_API_URL` debe apuntar a una colección REST compatible con las operaciones utilizadas por el frontend: GET, POST, PUT y DELETE.

Las variables con prefijo `VITE_` se incorporan al código del navegador durante la compilación. No coloques contraseñas, tokens privados ni claves secretas en ellas.

## Datos de ejemplo y privacidad

El archivo `db.json` incluye registros de demostración. Antes de publicar o desplegar el proyecto, sustituye cualquier información que pueda parecer un dato personal real por datos ficticios. No utilices este servidor local como backend de producción ni expongas información real sin controles de acceso adecuados.

---

<div align="center">

Desarrollado por **[Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)**

[Repositorio](https://github.com/KevPatterson/CRM-en-React)

</div>
