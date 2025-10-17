"# Servicio de Email

## Descripción
El servicio de email se encarga de manejar todas las comunicaciones por correo electrónico de la aplicación, incluyendo notificaciones, confirmaciones y alertas.

## Funcionalidades
- Envío de emails de confirmación de registro
- Notificaciones de nuevos comentarios
- Alertas de seguridad
- Recuperación de contraseña
- Plantillas de email personalizables

## Tecnologías
- Node.js
- Express
- Nodemailer
- Redis (para cola de mensajes)
- Docker

## Configuración
El servicio se ejecuta en un contenedor Docker y se puede configurar mediante variables de entorno:
- `PORT`: Puerto en el que se ejecuta el servicio (por defecto: 3003)
- `SMTP_HOST`: Servidor SMTP
- `SMTP_PORT`: Puerto SMTP
- `SMTP_USER`: Usuario SMTP
- `SMTP_PASS`: Contraseña SMTP
- `REDIS_URL`: URL de conexión a Redis

## Endpoints
- POST /email/send - Enviar email
- POST /email/template - Crear/actualizar plantilla
- GET /email/status/:id - Verificar estado de envío

## Docker
```dockerfile
# Ver Dockerfile en el directorio raíz del servicio
```

## Cola de Mensajes
El servicio utiliza Redis como sistema de cola de mensajes para garantizar la entrega confiable de emails y manejar picos de carga.
