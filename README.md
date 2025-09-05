                                                                      # TP de Programación - Sistema de Gestión con Roles

Sistema completo de gestión con autenticación, autorización y control de roles desarrollado con Node.js/Express y React.

## 🚀 Características

### Backend
- **Autenticación JWT** con middleware de verificación
- **Control de roles** (usuario/admin) con middleware `isAdmin`
- **Endpoints protegidos** para productos y usuarios
- **Gestión de usuarios** con capacidad de cambio de roles (solo admin)
- **CRUD completo** de productos (solo admin)
- **Validación de datos** y manejo de errores

### Frontend
- **Rutas protegidas** con `PrivateRoute` y `PublicRoute`
- **Navbar condicional** basado en autenticación y rol
- **Panel de administración** exclusivo para admins
- **Gestión visual de roles** de usuarios
- **Interfaz moderna** con CSS responsivo
- **Notificaciones toast** para feedback visual

## 📋 Requisitos Previos

- Node.js (v14 o superior)
- MongoDB (local o remoto)
- npm o yarn

## 🛠️ Instalación

### 1. Clonar el repositorio
```bash
git clone <url-del-repositorio>
cd "TP de Programacion"
```

### 2. Configurar Backend
```bash
cd backend
npm install
```

Crear archivo `.env` con las siguientes variables:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/tp_programacion
JWT_SECRET=tu_clave_secreta_jwt_muy_segura
NODE_ENV=development
```

### 3. Configurar Frontend
```bash
cd ../frontend
npm install
```

## 🚀 Ejecución

### Iniciar Backend
```bash
cd backend
npm run dev
# o
npm start
```
El servidor estará disponible en `http://localhost:5000`

### Iniciar Frontend
```bash
cd frontend
npm start
```
La aplicación estará disponible en `http://localhost:3000`

## 📚 Estructura del Proyecto

```
TP de Programacion/
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── productController.js
│   │   └── userController.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── User.js
│   │   └── Product.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── products.js
│   │   └── users.js
│   ├── .env
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.js
    │   │   ├── PrivateRoute.js
    │   │   └── PublicRoute.js
    │   ├── context/
    │   │   └── AuthContext.js
    │   ├── pages/
    │   │   ├── Admin.js
    │   │   ├── Home.js
    │   │   ├── Login.js
    │   │   ├── Products.js
    │   │   ├── Register.js
    │   │   └── Users.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## 🔐 Autenticación y Autorización

### Roles de Usuario
- **Usuario (`user`)**: Acceso de solo lectura a productos
- **Administrador (`admin`)**: Acceso completo a todas las funcionalidades

### Endpoints Protegidos

#### Productos (`/api/productos`)
- `GET /` - Ver productos (requiere autenticación)
- `GET /:id` - Ver producto específico (requiere autenticación)
- `POST /` - Crear producto (requiere admin)
- `PUT /:id` - Actualizar producto (requiere admin)
- `DELETE /:id` - Eliminar producto (requiere admin)

#### Usuarios (`/api/usuarios`)
- `GET /` - Listar usuarios (requiere admin)
- `GET /:id` - Ver usuario específico (requiere admin)
- `PUT /:id/rol` - Cambiar rol de usuario (requiere admin)
- `DELETE /:id` - Eliminar usuario (requiere admin)

#### Autenticación (`/api/auth`)
- `POST /register` - Registro de usuario
- `POST /login` - Inicio de sesión
- `GET /me` - Obtener perfil actual (requiere autenticación)

## 🎯 Funcionalidades Implementadas

### ✅ Criterios de Aceptación Cumplidos

1. **Usuario logueado no admin no puede crear/editar/eliminar productos**
   - Botones ocultos en la UI
   - Server devuelve 403 si se fuerza la petición

2. **Admin puede crear/editar/eliminar productos**
   - Interfaz completa de gestión de productos
   - Formularios modales para CRUD

3. **Admin puede cambiar el rol de otros usuarios desde la UI**
   - Tabla de usuarios con selects para cambio de rol
   - Validación para evitar que admin cambie su propio rol

4. **Las rutas /inicio-sesion y /registro no son accesibles si ya hay sesión**
   - Implementado con `PublicRoute` component

5. **Visual feedback en errores y éxitos**
   - Notificaciones toast para todas las operaciones
   - Mensajes de error específicos

## 🔧 Uso de la Aplicación

### Para Usuarios Regulares
1. Registrarse o iniciar sesión
2. Ver catálogo de productos
3. Navegar por la aplicación

### Para Administradores
1. Iniciar sesión con cuenta admin
2. Acceder al **Panel Admin** desde la navbar
3. **Gestionar Productos**:
   - Crear nuevos productos
   - Editar productos existentes
   - Eliminar productos
4. **Gestionar Usuarios**:
   - Ver lista de todos los usuarios
   - Cambiar roles de usuario a admin o viceversa
   - Eliminar usuarios (excepto su propia cuenta)

## 🛡️ Seguridad

- Contraseñas hasheadas con bcrypt
- Tokens JWT con expiración
- Validación de entrada en backend
- Middleware de autorización por roles
- Prevención de auto-modificación de roles de admin

## 🎨 Tecnologías Utilizadas

### Backend
- Node.js + Express.js
- MongoDB + Mongoose
- JWT para autenticación
- bcryptjs para hash de contraseñas
- CORS para peticiones cross-origin

### Frontend
- React 18
- React Router DOM para navegación
- Axios para peticiones HTTP
- React Toastify para notificaciones
- CSS moderno con Grid y Flexbox

## 🚨 Notas Importantes

1. **Primer Usuario Admin**: El primer usuario registrado debe ser promovido manualmente a admin en la base de datos o crear un script de seed.

2. **Variables de Entorno**: Asegúrate de cambiar `JWT_SECRET` en producción.

3. **Base de Datos**: MongoDB debe estar ejecutándose antes de iniciar el backend.

4. **Puertos**: Backend en puerto 5000, Frontend en puerto 3000 (configurado proxy en package.json).

## 📝 Próximas Mejoras

- Dashboard con estadísticas
- Filtros y búsqueda de productos
- Paginación de resultados
- Subida de imágenes para productos
- Logs de auditoría
- Tests unitarios e integración

---

**Desarrollado como parte del TP de Programación - Sistema completo con autenticación y control de roles**
# Gestor-De-Roles
# Gestor-De-Roles
# Gestor-De-Roles
# Gestor-De-Roles
