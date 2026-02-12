"# Servicio de Blog

## Descripción
El servicio de blog maneja la creación, lectura, actualización y eliminación de publicaciones y comentarios del blog.

## Funcionalidades
- Gestión de publicaciones (CRUD)
- Gestión de comentarios
- Categorización de publicaciones
- Sistema de etiquetas
- Búsqueda y filtrado

## Tecnologías
- Node.js
- Express
- MongoDB
- Docker

## Configuración
El servicio se ejecuta en un contenedor Docker y se puede configurar mediante variables de entorno:
- `PORT`: Puerto en el que se ejecuta el servicio (por defecto: 3002)
- `MONGODB_URI`: URI de conexión a MongoDB
- `AUTH_SERVICE_URL`: URL del servicio de autenticación

## Endpoints
- GET /posts - Obtener todas las publicaciones
- GET /posts/:id - Obtener una publicación específica
- POST /posts - Crear una nueva publicación
- PUT /posts/:id - Actualizar una publicación
- DELETE /posts/:id - Eliminar una publicación
- GET /posts/:id/comments - Obtener comentarios de una publicación
- POST /posts/:id/comments - Agregar un comentario

## Docker
```dockerfile
# Ver Dockerfile en el directorio raíz del servicio
```

## Dependencias
- Servicio de Autenticación: Para la validación de usuarios
- Servicio de Email: Para notificaciones
