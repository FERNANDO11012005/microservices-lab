"# Servicio de Autenticación

## Descripción
El servicio de autenticación es responsable de manejar el registro de usuarios, inicio de sesión y gestión de tokens JWT para la autenticación en toda la aplicación.

## Funcionalidades
- Registro de usuarios
- Inicio de sesión
- Generación y validación de tokens JWT
- Gestión de sesiones
- Recuperación de contraseña

## Tecnologías
- Node.js
- Express
- JWT (JSON Web Tokens)
- MongoDB
- Docker

## Configuración
El servicio se ejecuta en un contenedor Docker y se puede configurar a través de variables de entorno:
- `PORT`: Puerto en el que se ejecuta el servicio (por defecto: 3001)
- `MONGODB_URI`: URI de conexión a MongoDB
- `JWT_SECRET`: Clave secreta para firmar los tokens JWT

## Endpoints
- POST /auth/register - Registro de nuevos usuarios
- POST /auth/login - Inicio de sesión
- POST /auth/logout - Cierre de sesión
- GET /auth/verify - Verificación de token
- POST /auth/reset-password - Solicitud de restablecimiento de contraseña

## Docker
```dockerfile
# Ver Dockerfile en el directorio raíz del servicio
```
