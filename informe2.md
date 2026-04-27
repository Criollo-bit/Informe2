# Contenedores servidor web
## 1. Titulo

Creación, personalización y manipulación de servidores web Nginx mediante contenedores Docker.

## 2. Tiempo de duración

45 minutos 

## 3. Fundamentos:

Docker es una plataforma de software open-source que permite empaquetar, distribuir y ejecutar aplicaciones en contenedores aislados, facilitando un despliegue rápido y portable en cualquier entorno . A diferencia de las máquinas virtuales tradicionales, que emulan hardware completo, los contenedores Docker comparten el kernel del sistema operativo anfitrión, lo que los hace mucho más livianos, eficientes en recursos y rápidos de iniciar (generalmente en segundos) .

En esta práctica, utilizamos la imagen oficial de Nginx (disponible en Docker Hub como nginx:latest), uno de los servidores web más populares y robustos del mundo, utilizado por más del 30% de los sitios web top según encuestas como W3Techs .

![Captura cli](img/explicacion.png)

El despliegue de microservicios en Docker se basa en el principio de aislamiento: cada contenedor ejecuta una aplicación con su propio sistema de archivos, librerías y dependencias, sin interferir con otros . Al correr docker run -d -p 8089:80 nginx, creamos una instancia aislada que mapea el puerto 8089 del host al puerto 80 del contenedor, permitiendo acceso externo al servicio web (por ejemplo, visitando http://localhost:8089 en un navegador) . Dentro del contenedor Nginx, la ruta clave es /usr/share/nginx/html/, donde reside el archivo index.html predeterminado servido al cliente .

![Captura cli](img/localhost.jpeg)

Para personalizar el contenido sin reconstruir la imagen, usamos docker cp como herramienta bidireccional de transferencia de archivos: por ejemplo, docker cp mi-index.html <container_id>:/usr/share/nginx/html/index.html copia archivos del host al contenedor (y viceversa con --follow-link), asegurando persistencia y flexibilidad sin acceder a la terminal interna .


## 4. Conocimientos previos.
   
Para realizar esta práctica el estudiante necesitó tener claro los siguientes temas:

- Conceptos básicos de virtualización y contenedores.
- Gestión de puertos (Localhost y mapeo de puertos).
- Comandos básicos de Docker.
- Edición de archivos HTML básicos.

## 5. Objetivos a alcanzar
   
- Desplegar múltiples instancias de servidores web Nginx de forma simultánea.

- Configurar el mapeo de puertos para evitar conflictos en el sistema anfitrión.

- Manipular el contenido estático de un contenedor mediante la transferencia y edición de archivos.
  
## 6. Equipo necesario:
  
- Computador con sistema operativo Windows.

- Docker Desktop instalado y configurado (WSL2 Engine).

- Navegador web (Chrome, Edge o Firefox).

## 7. Material de apoyo.
   
- Guía de la asignatura: Tarea autónoma semana 2.

- Documentación oficial de Docker: [docs.docker.com](https://docs.docker.com)
  
## 8. Procedimiento

Paso 1: Creación de contenedores** - Se desplegaron dos contenedores Nginx. El primero (`nginx1`) en el puerto 8089 y el segundo (`nginx2`) en el puerto 8090.

Paso 2: Extracción de archivos** - Se utilizó el comando `docker cp` para extraer los archivos `index.html` de ambos contenedores hacia el sistema anfitrión, renombrándolos como `index1.html` e `index2.html`.

Paso 3: Personalización** - Se editaron los archivos HTML localmente. En el archivo 1 se incluyó información institucional y en el archivo 2 información personal del estudiante.

Paso 4: Sincronización** - Se cargaron nuevamente los archivos editados a sus respectivos contenedores mediante `docker cp`, sobrescribiendo la configuración por defecto de Nginx.

Paso 5: Verificación** - Se comprobó el acceso mediante el navegador en las direcciones `localhost:8089` y `localhost:8090`.

Figura 1-1. Diagrama de la práctica.

<div align="center">
  <img src="img/diagrama.svg" alt="Figura 1-1" width="800"/>
  <p><b>Figura 1-1. Diagrama de flujo: Host <-> Contenedores Nginx.</b></p>
</div>

## 9. Resultados esperados:
    
Los resultados obtenidos al finalizar la práctica son los siguientes:

- **Aislamiento de Servicios:** Se logró ejecutar dos servidores web en la misma máquina sin conflictos gracias al manejo de puertos de Docker.

![Captura de contenedores activos](img/evidencia1.png)

- **Personalización de Contenido:** Se validó que el cambio de archivos en caliente (hot swap) es efectivo mediante comandos de copia, logrando mostrar información institucional.

![Captura de localhost 8089](img/evidencia2.png)

- **Identidad del Estudiante:** El segundo servidor refleja correctamente los datos personales, demostrando el control sobre la estructura interna del contenedor.

![Captura de localhost 8090](img/evidencia3.png)

- **Trazabilidad:** Se mantiene un registro de los IDs de los contenedores y los comandos ejecutados para futuras auditorías de despliegue.

## 10. Bibliografía
    
- Docker Inc. (2026). Docker Documentation. https://docs.docker.com/get-started/

- Nginx Engine. (2026). Nginx Official Image on Docker Hub. https://hub.docker.com/_/nginx
