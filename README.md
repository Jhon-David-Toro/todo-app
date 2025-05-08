# Todo-App

Este proyecto es una aplicación web desarrollada con **React**, **TypeScript** y **SASS**, enfocada en la gestión de tareas (To-Do App) con una interfaz moderna y funcional. Permite a los usuarios crear, clasificar, buscar y filtrar tareas según su estado: *Abierta*, *En progreso*, *Completada* o *Vencida*. También incluye un sistema de checklist y fechas de vencimiento.

Todos los datos se almacenan de forma persistente en **IndexedDB**, lo que permite conservar la información incluso al recargar la página o trabajar sin conexión.

🔗 [Ver aplicación en línea](https://jhon-toro.github.io/todo-app/)

---

## 📚 Tabla de Contenidos

- [🚀 Primeros Pasos](#🚀-primeros-pasos)
  - [Requisitos Previos](#requisitos-previos)
  - [Instalación](#instalación)
  - [Ejecutar la Aplicación](#ejecutar-la-aplicación)
- [🧩 Funcionalidades](#🧩-funcionalidades)
- [🎨 Personalización](#🎨-personalización)
- [🤝 Contribuciones](#🤝-contribuciones)
- [📄 Licencia](#📄-licencia)

---

## 🚀 Primeros Pasos

### Requisitos Previos

Asegúrate de tener instalado:

- **Node.js v18 o superior**
- **npm**

Descargar desde:

- Node.js: [https://nodejs.org](https://nodejs.org)
- npm: [https://www.npmjs.com](https://www.npmjs.com)

### Instalación

1. Clona el repositorio:

   ```bash
   git clone https://github.com/jhon-toro/todo-app.git
   cd todo-app
   ```
2. Asegúrate de usar Node v18:

   ```bash
   nvm use 18
   ```

3. Instala las dependencias:

   Verifique la versión del nodo con node -v o nvm list

   ```bash
   nvm use 18 -> Utilice la versión mínima de Node.js v18.x.x
   ```

   Siguiente, Instala las dependencias

   ```bash
   npm install
   ```
### Ejecutar la aplicación

Ejecute la aplicación en modo de desarrollo:

   ```bash
   npm run dev
   Open [http://localhost:5173] en su navegador para ver la aplicación.
   ```

### Uso

- Puedes buscar tareas por título.
- Puedes filtrar las tareas por diferentes estados: Abiertas, Completadas, Caducadas, En progreso.
- En la barra de navegación, puedes cambiar entre los temas Claro/Oscuro.
- Puedes crear tareas con título, descripción, lista de verificación y fecha de vencimiento.
- Puedes actualizar el estado de las tareas desde la barra lateral.
- Puedes usar comandos en la entrada, como: ELIMINAR, EDITAR, CREAR.
- Puedes crear una tarea simplemente ingresando su título.

en su navegador para ver la aplicación: [https://jhon-toro.github.io/todo-app/](https://https://jhon-toro.github.io/todo-app//).

### Personalización

Personaliza la aplicación según tus necesidades. Puedes modificar los elementos disponibles, los cambios y los estilos según tus preferencias.

### Contribuciones

¡Agradecemos tus contribuciones! Si encuentras algún problema o tienes sugerencias de mejora, abre una incidencia o crea una solicitud de incorporación de cambios.

### Licencia

Este proyecto está licenciado bajo la licencia MIT.

## ENGLISH

# Todo-App

This project is a web application developed with **React**, **TypeScript**, and **SASS**, focused on task management (To-Do App) with a modern and functional interface. It allows users to create, categorize, search, and filter tasks by status: *Open*, *In Progress*, *Completed*, or *Overdue*. It also includes a checklist and due date system.

All data is stored persistently in **IndexedDB**, allowing information to be retained even when reloading the page or working offline.

🔗 [View App Online](https://jhon-toro.github.io/todo-app/)

---

## 📚 Table of Contents

- [🚀 Getting Started](#🚀-getting-started)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Run the App](#run-the-app)
- [🧩 Features](#🧩-features)
- [🎨 Customization](#🎨-customization)
- [🤝 Contributions](#🤝-contributions)
- [📄 License](#📄-license)

---

## 🚀 Getting Started

### Requirements Preview

Make sure you have installed:

- **Node.js v18 or higher**
- **npm**

Download from:

- Node.js: [https://nodejs.org](https://nodejs.org)
- npm: [https://www.npmjs.com](https://www.npmjs.com)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/jhon-toro/todo-app.git
cd todo-app
```
2. Make sure you're using Node v18:

```bash
nvm use 18
```

3. Install dependencies:

Check the node version with node -v or nvm list

```bash
nvm use 18 -> Use the minimum version of Node.js v18.x.x
```

Next, Install Dependencies

```bash
npm install
```
### Run the Application

Run the application in development mode:

```bash
npm run dev
Open [http://localhost:5173] in your browser to view the application.
```

### Usage

- You can search for tasks by title.
- You can filter tasks by different statuses: Open, Completed, Expired, In Progress.
- In the navigation bar, you can switch between Light/Dark themes.
- You can create tasks with a title, description, checklist, and due date.
- You can update the status of tasks from the sidebar.
- You can use commands in the input, such as: DELETE, EDIT, CREATE.
- You can create a task simply by entering its title.

in your browser to view the app: [https://jhon-toro.github.io/todo-app/](https://https://jhon-toro.github.io/todo-app//).

### Customization

Customize the app to your needs. You can modify the available elements, switches, and styles to your liking.

### Contributions

We welcome your contributions! If you encounter any issues or have suggestions for improvements, please open an issue or create a pull request.

### License

This project is licensed under the MIT License.