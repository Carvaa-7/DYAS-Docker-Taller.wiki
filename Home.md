# Taller de Docker

**Integrante:** David Carvajal (davidcave@unisabana.edu.co)
**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana

Taller para construir imágenes propias, componer servicios con Docker Compose, balancear carga con Traefik, publicar en un registro y contenerizar el proyecto del equipo.

## 1. Imágenes

Se construyó la imagen `friendlyhello`, una app Flask con contador de visitas en Redis. Su Dockerfile usa una imagen base con versión fija (`python:3.14-slim`), instala primero las dependencias y después copia el código, corre con un usuario sin privilegios (`app`, uid 999) y define un `HEALTHCHECK` sobre `/health`. El `.dockerignore` deja fuera `data/` y los archivos de Compose.

<img width="1342" height="872" alt="arq1" src="https://github.com/user-attachments/assets/a38bf63e-eff1-4648-ab05-bc627c9b91e7" />


<img width="1901" height="171" alt="arq2" src="https://github.com/user-attachments/assets/df63feac-a308-4b8e-9124-fcd303aa9274" />

<img width="1907" height="482" alt="Arqui4" src="https://github.com/user-attachments/assets/f7ba994a-e2bf-4297-96e0-423daeefee16" />


## 2. Caché de capas

Al cambiar `app.py`, la capa `RUN pip install` aparece como `CACHED`, porque `requirements.txt` no cambió.

[CAPTURA: build con pip install en CACHED]

Comparación con el orden alternativo (`COPY . .` antes de `pip install`, en `Dockerfile.malo`):

| Orden | pip install | Tiempo |
|---|---|---|
| Dependencias primero | CACHED | 2,48 s |
| `COPY . .` primero | se reejecuta | 11,93 s |


<img width="1137" height="696" alt="Arqui6" src="https://github.com/user-attachments/assets/fce4ddfd-9b4d-41b9-a0e9-94f1ce0aaf68" />
<img width="1906" height="966" alt="Arqui7" src="https://github.com/user-attachments/assets/0ccb07b5-e4c9-482e-a513-f3bd1f5f8227" />

Con el orden malo, cualquier cambio en el código invalida la capa del `COPY . .` y todas las siguientes, así que pip reinstala paquetes que no cambiaron.

## 3. Compose

`docker-compose.yaml` levanta `web` y `redis`. Redis tiene `healthcheck` y `web` usa `depends_on` con `condition: service_healthy`, así que no arranca hasta que Redis responde. Los datos de Redis quedan en `./data`.

<img width="1917" height="940" alt="Arqui8" src="https://github.com/user-attachments/assets/d2070e24-7fbb-46b9-9d30-b50ba2c7dd6f" />

<img width="1487" height="102" alt="Arqui9" src="https://github.com/user-attachments/assets/8e9ca833-5852-420f-882f-a5e2af25a4c7" />


## 4. Balanceo de carga

`docker-compose.traefik.yaml` levanta 5 réplicas de `web` detrás de Traefik (`--scale web=5`). El hostname cambia entre recargas y el contador sigue subiendo, porque todas las réplicas comparten el mismo Redis.
<img width="1917" height="957" alt="Arqui11" src="https://github.com/user-attachments/assets/56379c04-afd7-4d63-9fd6-a2a214162d54" />

<img width="1902" height="947" alt="Arqui12" src="https://github.com/user-attachments/assets/c7180264-d321-4d71-811c-61dc0a

<img width="1917" height="957" alt="Arqui13" src="https://github.com/user-attachments/assets/e2920621-6877-40a7-8083-6295276aa7b2" />


<img width="1917" height="296" alt="Arqui15" src="https://github.com/user-attachments/assets/2c722d91-ec98-45a2-b2d3-56b1789c25c5" />


<img width="1917" height="957" alt="Arqui14" src="https://github.com/user-attachments/assets/5dd96681-4081-4d19-9051-a026a09f1739" />


## 5. Registro (Docker Hub)

Imagen publicada con dos etiquetas: https://hub.docker.com/r/carvaa7/friendlyhello (`0.1.0` y `latest`, mismo digest).
<img width="1917" height="827" alt="Arqui17" src="https://github.com/user-attachments/assets/b09604dd-3c58-4045-b1a6-5eb700c7fe19" />


- **Ejercicio 1:** `docker-compose.hub.yaml` usa `image: carvaa7/friendlyhello:0.1.0` en lugar de `build: .`.
- **Ejercicio 2:** `docker-compose.companero.yaml` usa la imagen de un compañero, `diegogopa/friendlyhello:0.1.0`.

<img width="1632" height="96" alt="Arqui19" src="https://github.com/user-attachments/assets/0a1e2c9b-58c9-4489-9a5d-2dcfd44f3cce" />
<img width="1627" height="225" alt="Arqui21" src="https://github.com/user-attachments/assets/5ca63507-338e-4ae1-83b3-d5729f74b9f0" />


## 6. Proyecto del equipo (CampusFix)

El proyecto es Java 21 con Maven, pero **no usa Spring Boot**: se arranca con `mvn compile exec:java`, así que `mvn package` no genera un jar ejecutable con todo adentro. El Dockerfile multi-stage adapta el ejemplo del taller: la etapa `build` compila y reúne las dependencias con `dependency:copy-dependencies`, y la imagen final solo contiene el JRE, el jar y las librerías, y arranca con `java -cp "app.jar:lib/*"`. Corre como usuario `app` y su `HEALTHCHECK` consulta `/salud`.

Rama: https://github.com/Jcstevez/CampusFix/tree/feature/docker (commit `6b4a6b8`).


<img width="1912" height="327" alt="Arqui23" src="https://github.com/user-attachments/assets/191b57b7-3f3e-4863-829f-f0edc30b4db1" />

<img width="1912" height="267" alt="Arqui24" src="https://github.com/user-attachments/assets/77651fe7-f178-450d-a591-a1b12ad83c5b" />

<img width="1917" height="955" alt="Arqui25" src="https://github.com/user-attachments/assets/3ae32eb2-e46b-4c5a-8d12-eba36ae1c62c" />

<img width="1361" height="55" alt="Arqui27" src="https://github.com/user-attachments/assets/4ce63654-5ac9-4f2f-8ef2-33998cfe024a" />


## 7. Reflexión final

**¿Diferencia entre imagen y contenedor? ¿Y entre volumen y capa de escritura?**
La imagen es la plantilla de solo lectura; el contenedor es una instancia en ejecución. Un contenedor agrega una capa de escritura temporal que se borra con él. Un volumen vive fuera del contenedor y conserva los datos (como `data/` de Redis).

**¿Por qué el orden del Dockerfile afecta el tiempo de construcción?**
Docker reutiliza las capas hasta la primera que cambia y reconstruye todo lo que viene después. Poner primero lo que cambia poco (dependencias) y al final lo que cambia mucho (código) hizo que el build pasara de 11,93 s a 2,48 s.

**¿Por qué 5 réplicas en una máquina no dan alta disponibilidad?**
Si esa máquina o su Docker falla, caen las 5 a la vez. Además Traefik y Redis son un solo punto de falla. Para alta disponibilidad hacen falta varios nodos y un orquestador.

**¿Riesgos de una imagen que corre como root o trae herramientas de compilación?**
Si alguien compromete la aplicación, tendría permisos de root dentro del contenedor. Las herramientas de compilación (Maven, JDK, código fuente) agrandan la imagen y la superficie de ataque. El multi-stage deja solo el JRE y el jar.Welcome to the DYAS-Docker-Taller wiki!
