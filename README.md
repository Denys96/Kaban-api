# 🎯 Kaban Task Manager - Frontend

<div align="center">

![React](https://img.shields.io/badge/React-18.2.0-blue?style=for-the-badge&logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)
![Vite](https://img.shields.io/badge/Vite-4.4.5-purple?style=for-the-badge&logo=vite)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3.3.3-cyan?style=for-the-badge&logo=tailwindcss)
![ReactDnD](https://img.shields.io/badge/react--dnd-drag%20%26%20drop-orange?style=for-the-badge&logo=react)

</div>

---

## 📖 Descripción

**Kaban Task Manager** es una aplicación **frontend moderna** para la gestión visual de tareas basada en la metodología **Kanban**.  
Desarrollada con **React.js**, **Vite** y **TailwindCSS**, permite organizar y mover tareas entre columnas de forma ágil e intuitiva gracias a **React DnD**.

La interfaz ofrece una experiencia fluida, rápida y adaptable a cualquier dispositivo, conectándose fácilmente con una API RESTful externa para manejar datos de tableros, tarjetas y tareas.

---

## ✨ Características

### 🎯 Sistema Kanban  
Organiza las tareas en columnas representando estados del flujo de trabajo:
- Pendiente 🕐  
- En progreso ⚙️  
- Completado ✅  

### 🖱️ Drag & Drop  
Arrastra y suelta las tarjetas entre columnas gracias a **React DnD**, manteniendo la posición y el estado sincronizado.

### 📱 Diseño Responsivo  
Optimizado para **desktop, tablets y móviles** mediante **TailwindCSS**.

### 🎨 Interfaz Moderna  
UI limpia, minimalista y centrada en la productividad.

### ⚡ Rápido y Ligero  
Construido con **Vite**, garantizando recarga instantánea y un rendimiento sobresaliente.

---

## 🧩 Tecnologías Utilizadas

⚛️ React.js – Biblioteca principal

🚀 Vite – Entorno de desarrollo rápido

🎨 Tailwind CSS – Framework de estilos moderno

🎯 React DnD – Drag & Drop interactivo

💎 React Icons – Iconografía

🧠 Context API / Hooks – Manejo del estado y lógica reutilizable

---

## 📁 Estructura del Proyecto

```text
src/
├── components/     Componentes reutilizables
├── hooks/          Custom hooks
├── services/       Funciones de servicio y consumo de la api
└── utils/          Estilos globales
```
---

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/Denys96/Kaban-api.git

# Entrar al directorio
cd Kaban-api

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```
---

## 💡 Uso

La aplicación se conecta automáticamente con la API de backend para gestionar:

📋 Tableros

🗂️ Tarjetas

✅ Tareas

Permite moverlas fácilmente entre columnas mediante drag & drop, reflejando el flujo de trabajo real de un entorno Kanban.
