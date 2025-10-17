"# Frontend de la Aplicación

## Descripción
Frontend de la aplicación de blog construido con React, proporcionando una interfaz de usuario moderna y responsive para interactuar con los servicios backend.

## Funcionalidades
- Interfaz de usuario responsive
- Gestión de autenticación
- Editor de publicaciones con formato enriquecido
- Sistema de comentarios en tiempo real
- Búsqueda y filtrado de publicaciones
- Gestión de perfil de usuario

## Tecnologías
- React
- TypeScript
- Redux/Redux Toolkit
- Material-UI/Tailwind CSS
- Docker

## Configuración
El servicio se ejecuta en un contenedor Docker y se puede configurar mediante variables de entorno:
- `PORT`: Puerto en el que se ejecuta el servicio (por defecto: 3000)
- `REACT_APP_API_URL`: URL base para los servicios backend
- `REACT_APP_AUTH_URL`: URL del servicio de autenticación

## Scripts Disponibles
- `npm start`: Inicia el servidor de desarrollo
- `npm build`: Construye la aplicación para producción
- `npm test`: Ejecuta las pruebas
- `npm run lint`: Ejecuta el linter

## Docker
```dockerfile
# Ver Dockerfile en el directorio raíz del servicio
```

## Integración con Servicios
- Servicio de Autenticación: Para manejo de sesiones
- Servicio de Blog: Para gestión de contenido
- Servicio de Email: Para notificaciones
