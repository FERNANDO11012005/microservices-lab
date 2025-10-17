"# Reverse Proxy (Nginx)

## Descripción
Servicio de proxy inverso implementado con Nginx que actúa como punto de entrada único para todos los servicios de la aplicación, proporcionando balanceo de carga y enrutamiento.

## Funcionalidades
- Enrutamiento de solicitudes a los servicios correspondientes
- Terminación SSL/TLS
- Balanceo de carga
- Caché de contenido estático
- Compresión gzip
- Límites de tasa y protección DDoS básica

## Tecnologías
- Nginx
- Docker

## Configuración
El servicio se configura a través del archivo nginx.conf y variables de entorno:
- Puerto: 80 (HTTP) y 443 (HTTPS)
- Certificados SSL en /etc/nginx/ssl/
- Archivos de configuración en /etc/nginx/conf.d/

## Rutas
- / -> Frontend (Puerto 3000)
- /api/auth -> Servicio de Autenticación (Puerto 3001)
- /api/blog -> Servicio de Blog (Puerto 3002)
- /api/email -> Servicio de Email (Puerto 3003)

## Docker
```dockerfile
# Ver Dockerfile en el directorio raíz del servicio
```

## Seguridad
- Configuración de headers de seguridad
- Límites de conexiones por IP
- Protección contra ataques comunes
- Redirects HTTP a HTTPS
