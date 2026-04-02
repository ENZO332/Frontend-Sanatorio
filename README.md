# Frontend - Sistema de Guardia Hospitalaria

Aplicación web desarrollada para la gestión de pacientes en una guardia hospitalaria, permitiendo registrar ingresos, visualizar la cola de atención y gestionar el flujo de pacientes según su nivel de emergencia.

Este proyecto fue desarrollado como parte de un TFI para la materia "Ingeniería de Software" del 4to nivel.

---

## Tecnologías utilizadas

- Next.js
- React
- Material UI
- JavaScript
- CSS

---

## Funcionalidades principales

- Autenticación de usuarios
- Registro de pacientes
- Registro de ingresos a guardia
- Clasificación por nivel de emergencia
- Visualización de la cola de atención
- Atención de pacientes en espera
- Consulta de pacientes en atención
- Visualización del detalle de cada ingreso

---

## Arquitectura

El frontend está organizado siguiendo una estructura modular:

- Pages → Rutas principales de la aplicación
- Components → Componentes reutilizables de UI
- Services → Comunicación con la API backend
- Models → Representación de datos
- Hooks → Lógica reutilizable

---

## Conexión con el backend

El frontend consume la API REST desarrollada en el backend:

https://github.com/ENZO332/Backend-Sanatorio

La URL del backend se configura mediante variables de entorno:

NEXT_PUBLIC_API_URL=http://localhost:8080

---

## Configuración y ejecución

1. Clonar el repositorio

git clone https://github.com/ENZO332/Frontend-Sanatorio.git  
cd Frontend-Sanatorio  

---

2. Instalar dependencias

npm install  

---

3. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto:

NEXT_PUBLIC_API_URL=http://localhost:8080  

---

4. Ejecutar la aplicación

npm run dev  

---

5. Abrir en navegador

http://localhost:3000  

---

## Estado del proyecto

✔ Versión estable funcional  
En constante mejora  

---

## Autor

Enzo Juarez  
Estudiante de Ingeniería en Sistemas – UTN  

---

## Notas

Este proyecto fue desarrollado como parte de una práctica académica orientada a simular un sistema real de gestión hospitalaria, integrando frontend y backend para representar un flujo completo de atención médica.
