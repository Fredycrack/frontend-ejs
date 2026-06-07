# Frontend EJS - Gestión de Usuarios

Aplicación web construida con **Node.js + Express + EJS** que se conecta a la
API REST del backend (`backend-api-usuarios`) mediante `node-fetch`.

- El **backend** corre en el puerto **3000**.
- El **frontend** corre en el puerto **4000**.

Ambos deben estar ejecutándose en terminales separadas.

## Estructura

```
frontend-ejs/
├── index.js                        # Punto de entrada del servidor
├── package.json
├── app/
│   ├── controllers/
│   │   └── controller.views.js     # Funciones de cada vista
│   ├── middleware/
│   │   └── auth.middleware.js       # Verificación de sesión
│   └── routes/
│       └── routes.views.js          # Definición de rutas
├── views/                           # Plantillas EJS
│   ├── login.ejs
│   ├── menu.ejs
│   ├── listar.ejs
│   ├── crear.ejs
│   └── editar.ejs
└── public/
    └── style.css                    # Estilos
```

## Instalación

1. Instalar dependencias:

```
npm install
```

2. Levantar primero el backend (puerto 3000) en otra terminal.

3. Levantar el frontend:

```
npm run dev
```

4. Abrir el navegador en http://localhost:4000/

## Credenciales de prueba

Usuario: `admin` — Contraseña: `1234` (definidas en el backend).

## Stack

Node.js · Express · EJS · express-session · node-fetch
