# Ejemplo Cloud Native App W11 + WSL

---
## Cómo levantar la aplicación localmente

Este proyecto utiliza las herramientas integradas de Spring Boot para generar la imagen de Docker sin necesidad de un `Dockerfile`.

**1. Construir la imagen de Docker:**
Primero, compila el código y genera la imagen usando Maven (o Gradle). Asegúrate de tener Docker corriendo en tu máquina.

Con Maven:
```bash
./gradlew bootBuildImage
```

---

Es muy común olvidar estos comandos de configuración, especialmente cuando las herramientas modernas automatizan tantas cosas que dejamos de hacerlas manualmente.

Lo que recuerdas sobre Spring Boot creando la imagen sin un `Dockerfile` es una característica genial llamada **Cloud Native Buildpacks** (disponible desde Spring Boot 2.3). Básicamente, Spring analiza tu proyecto y lo empaqueta automáticamente.

Aquí tienes los comandos exactos para tu `README.md`, seguidos de las explicaciones y analogías.

### Los Comandos para tu README

Puedes copiar y pegar esta sección directamente en tu documentación:

## Cómo levantar la aplicación localmente

Este proyecto utiliza las herramientas integradas de Spring Boot para generar la imagen de Docker sin necesidad de un `Dockerfile`.

**1. Construir la imagen de Docker:**
Primero, compila el código y genera la imagen usando Maven (o Gradle). Asegúrate de tener Docker corriendo en tu máquina.

Con Gradle:
```bash
./mvnw spring-boot:build-image

```

*(Si usas Gradle, el comando es: `./gradlew bootBuildImage`)*

**2. Levantar la infraestructura:**
Una vez creada la imagen, levanta la aplicación y sus dependencias (bases de datos, etc.) usando Docker Compose en segundo plano (detached mode):

```bash
docker compose up -d

```

**Para detener y limpiar los contenedores:**

```bash
docker compose down

```

**Para ver las imagenes:**

El comando de Spring Boot no te deja un archivo suelto en una carpeta. Lo que hace es compilar tu aplicación, empaquetarla usando los Buildpacks que mencionamos antes, y entregarla directamente al motor de Docker (el Docker Daemon) que está corriendo en el fondo de tu máquina

```bash
docker images

```

**Ver lo que está en ejecución (Los Contenedores Vivos):**

```bash
docker ps

```

**Ver todo incluso lo apagado**

```bash
docker ps -a
```

---

### Los Conceptos (con Analogías)


Para refrescar la memoria, aquí te explico cómo encaja cada pieza del rompecabezas:

**1. Spring Boot Buildpacks (El "Dockerfile" invisible)**
* **El Concepto:** En lugar de escribir un archivo de texto (`Dockerfile`) con instrucciones paso a paso sobre cómo instalar Java, copiar tu archivo `.jar` y exponer puertos, Spring Boot usa un "Buildpack" que detecta que tu app es de Java y ensambla la imagen de Docker con las mejores prácticas de seguridad y rendimiento de forma automática.
* **La Analogía:** Es como tener un chef personal. En lugar de tener que escribirle una receta super detallada de cómo empacar la comida en un recipiente (el Dockerfile), simplemente le entregas los ingredientes (tu código). El chef ya sabe exactamente en qué tipo de *bento box* debe ir, lo sella al vacío y te lo entrega listo para llevar.

**2. Imagen de Docker (Docker Image)**
* **El Concepto:** Es un paquete estático y de solo lectura que contiene tu código compilado, el entorno de ejecución (el JRE de Java), las librerías y las variables de entorno necesarias para que tu app funcione.
* **La Analogía:** Piensa en la imagen de Docker como **el cartucho de un videojuego**. El cartucho contiene el juego y todos sus recursos empaquetados. Está diseñado para que, sin importar si lo conectas en tu consola o en la de un amigo, el juego corra exactamente igual sin problemas de compatibilidad.

**3. Contenedor de Docker (Docker Container)**
* **El Concepto:** Es una instancia viva y en ejecución de tu Imagen de Docker. Puedes tener múltiples contenedores corriendo a partir de una sola imagen.
* **La Analogía:** Si la imagen es el "cartucho del videojuego", el contenedor es **la consola encendida corriendo ese juego** en este momento. Está aislado, no ensucia el resto del sistema operativo de tu computadora, y cuando lo apagas o lo destruyes, puedes volver a iniciar uno nuevo idéntico desde cero.

**4. Docker Compose**

* **El Concepto:** Es una herramienta que te permite definir y ejecutar aplicaciones que requieren múltiples contenedores (por ejemplo, tu app Java + una base de datos PostgreSQL + un caché Redis) usando un único archivo de configuración (`docker-compose.yml`).
* **La Analogía:** Imagina que tu sistema es una banda de música. Tienes al cantante (tu app Spring Boot) y al baterista (tu base de datos). Ponerlos a tocar uno por uno manualmente (usando comandos largos de `docker run ...`) y rogar que se escuchen entre sí es un dolor de cabeza. Docker Compose es el **director de orquesta**. Tú le das la partitura (el archivo `.yml`) y él se encarga de llamar a todos al escenario, conectarlos con los cables correctos y hacer que empiecen a tocar al mismo tiempo en perfecta sincronía.

---