

## 🚀 Ejecución local con Docker

Proyecto simple cloud native para probar windows 11 con WSL. Este proyecto está configurado para ejecutarse fácilmente utilizando contenedores. Asegúrate de tener Docker y Docker Compose instalados y corriendo en tu máquina.

### 1. Levantar la aplicación

Para construir la imagen de Spring Boot y levantar todos los servicios definidos (como la aplicación y la base de datos), abre tu terminal en la raíz del proyecto y ejecuta:

```bash
docker compose up --build