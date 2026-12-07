# Repaso UT2 · Despliegue de Aplicaciones Web

**Implantación de aplicaciones en servidores web** · 2.º CFGS DAW · CIFP Zonzamas

Este documento tiene dos partes:

1. **[Teoría](#parte-1--teoría)**: resumen de los apuntes de la UT2 y de las prácticas 2.1 a 2.4, ordenado por documento y apartado.
2. **[Preguntas resueltas](#parte-2--preguntas-resueltas)**: las 239 preguntas del [simulacro interactivo](https://jaimegdaw.github.io/simulacro-dpl-ut1/ut2.html). Cada una tiene la respuesta y la explicación dentro de un desplegable: intenta responder antes de abrirlo.

> **Puntuación del examen:** +1 acierto · −⅓ fallo (3 fallos restan 1) · 0 en blanco. Responder al azar con 4 opciones da 0 de media. Si descartas una opción, ya compensa responder.

---

## Índice

- [Parte 1 · Teoría](#parte-1--teoría)
  - [1. Docker para el servidor web](#1-docker-para-el-servidor-web)
  - [2. Configuración de Nginx: contextos, herencia y parámetros](#2-configuración-de-nginx-contextos-herencia-y-parámetros)
  - [3. Cómo elige Nginx un location](#3-cómo-elige-nginx-un-location)
  - [4. Módulos](#4-módulos)
  - [5. Hosts virtuales](#5-hosts-virtuales)
  - [6. Nginx y PHP-FPM](#6-nginx-y-php-fpm)
  - [7. Control de acceso por IP](#7-control-de-acceso-por-ip)
  - [8. Autenticación básica](#8-autenticación-básica)
  - [9. satisfy y limitación de intentos](#9-satisfy-y-limitación-de-intentos)
  - [10. MariaDB, volúmenes y Dockerfile](#10-mariadb-volúmenes-y-dockerfile)
  - [11. Contraseñas, sesiones y auth_request](#11-contraseñas-sesiones-y-auth_request)
  - [12. Certificados y CA propia](#12-certificados-y-ca-propia)
  - [13. HTTPS bien configurado](#13-https-bien-configurado)
  - [14. Cabeceras de seguridad](#14-cabeceras-de-seguridad)
  - [15. Nginx como proxy de aplicaciones](#15-nginx-como-proxy-de-aplicaciones)
  - [16. Imagen propia de Nginx](#16-imagen-propia-de-nginx)
  - [17. Logs, análisis y observabilidad](#17-logs-análisis-y-observabilidad)
  - [18. Nube, documentación y checklist](#18-nube-documentación-y-checklist)
  - [Tabla de códigos HTTP de la unidad](#tabla-de-códigos-http-de-la-unidad)
  - [Qué orden aplica cada cambio](#qué-orden-aplica-cada-cambio)
  - [Mitos frecuentes](#mitos-frecuentes)
- [Parte 2 · Preguntas resueltas](#parte-2--preguntas-resueltas)
  - [Apuntes UT2 · Implantación de aplicaciones en servidores web](#apuntes-ut2--implantación-de-aplicaciones-en-servidores-web)
  - [P2.1 · Teoría · Nginx y PHP en Docker](#p21--teoría--nginx-y-php-en-docker)
  - [P2.1 · Enunciado · Mi primer servidor en contenedores](#p21--enunciado--mi-primer-servidor-en-contenedores)
  - [P2.2 · Teoría · Control de acceso y autenticación básica](#p22--teoría--control-de-acceso-y-autenticación-básica)
  - [P2.2 · Enunciado · Zona privada: quién entra](#p22--enunciado--zona-privada-quién-entra)
  - [P2.3 · Teoría · Nginx, PHP y MariaDB en Docker](#p23--teoría--nginx-php-y-mariadb-en-docker)
  - [P2.3 · Enunciado · Usuarios en una tabla](#p23--enunciado--usuarios-en-una-tabla)
  - [P2.4 · Teoría · Módulos, HTTPS, logs e imagen propia](#p24--teoría--módulos-https-logs-e-imagen-propia)
  - [P2.4 · Enunciado · De laboratorio a producción](#p24--enunciado--de-laboratorio-a-producción)

---

# Parte 1 · Teoría

## 1. Docker para el servidor web

*Fuentes: Apuntes UT2 · apartados 1-2 · P2.1 Teoría · apartados 1-9*

### Máquina virtual frente a contenedor

| | Máquina virtual | Contenedor |
|---|---|---|
| Qué es | Un ordenador simulado con su propio sistema operativo | Un **proceso aislado** que comparte el **kernel del anfitrión** |
| Arranque | Minutos | Segundos |
| Tamaño | Gigas | Megas |
| Aislamiento | Más fuerte | Menor |

### Imagen, contenedor y registro

- **Imagen**: plantilla de solo lectura. Se nombra `repositorio:etiqueta`, por ejemplo `nginx:1.30-alpine` (Nginx 1.30 sobre Alpine Linux).
- **Contenedor**: una instancia en marcha de una imagen, con su propia capa de escritura.
- **Registro**: servidor de imágenes, como Docker Hub.
- **Fija siempre la versión.** Con `nginx` a secas o `latest`, el mismo compose.yaml puede descargar otra versión dentro de un mes y dejar de funcionar sin que nadie haya tocado nada.

### La vida de un contenedor

`docker run` crea y arranca → **Up** (en marcha) → `docker stop` → **Exited** (parado, conserva sus datos; `docker start` lo vuelve a arrancar) → `docker rm` → borrado.

- `logs`, `exec` y `ps` solo funcionan con el contenedor en marcha.
- `--rm` borra el contenedor al pararse (para contenedores de usar y tirar).
- **Lo que pasa dentro se pierde:** un cambio hecho con `docker exec` vive en la capa de escritura y desaparece al recrear el contenedor. Nada importante se guarda «a mano» dentro.

### Puertos y montajes

- `-p 8081:80` → **izquierda = fuera (la VM)**, **derecha = dentro (el contenedor)**. Tres contenedores pueden usar su 80 interno con 8081, 8082 y 8083 fuera.
- **Bind mount** (`./sites:/var/www:ro`): una carpeta de la VM. Sirve para lo que editas tú. `:ro` = solo lectura para el contenedor.
- **Volumen con nombre** (`datos:/var/lib/mysql`): lo gestiona Docker. Sirve para datos, como los de una base de datos.
- **Dos trampas:**
  1. Montar una carpeta **tapa** lo que la imagen tenía en esa ruta. Si montas un `conf.d` vacío, desaparece el `default.conf` de la imagen.
  2. Si montas un **fichero que no existe** en la VM, Docker crea en su lugar una **carpeta vacía** y el servicio falla («Are you trying to mount a directory onto a file?»). Primero crea el fichero; por ejemplo, copia la configuración de la imagen con `docker run --rm nginx:1.30-alpine cat /etc/nginx/nginx.conf > nginx/nginx.conf`.

### Docker Compose

| Orden | Qué hace |
|---|---|
| `docker compose config` | Valida la sintaxis de compose.yaml (y muestra las variables ya sustituidas) |
| `docker compose up -d` | Crea o **recrea** lo que haya cambiado y arranca en segundo plano |
| `docker compose ps` | Estado de los servicios (Up, Restarting, healthy…) |
| `docker compose logs web` | Salida del servicio; lo primero que se mira si está en Restarting |
| `docker compose exec web …` | Ejecuta una orden en un contenedor en marcha |
| `docker compose restart php` | Reinicia el servicio sin recrearlo |
| `docker compose down` | Para y borra contenedores y red. **Las carpetas montadas no se tocan** |
| `docker compose down -v` | Lo mismo y **además borra los volúmenes** (y sus datos) |

- **YAML:** la sangría marca la jerarquía, siempre con espacios (dos por nivel). Un `ports` con 3 espacios no queda dentro del servicio.
- **Nombres:** en la carpeta `p21-ana`, el servicio `web` crea el contenedor `p21-ana-web-1`, y el volumen `datos_db` se llama `p21-ana_datos_db`.
- **Red de Compose:** todos los servicios del proyecto comparten una red interna donde Docker hace de DNS. Nginx llega a PHP con `php:9000` y PHP a MariaDB con `db:3306`, **sin publicar puertos**. Las IP internas pueden cambiar; los nombres, no.
- **Errores típicos:**
  - `permission denied … docker.sock` → tu usuario no está en el grupo docker: `sudo usermod -aG docker $USER` y volver a iniciar sesión.
  - `Bind for 0.0.0.0:80 failed: port is already allocated` → otro proceso ocupa el 80, como el Nginx de la UT1 (`sudo systemctl disable --now nginx`) u otro proyecto Compose en marcha. Se comprueba con `sudo ss -lntp`.
  - Servicio en **Restarting** → `docker compose logs web`.

---

## 2. Configuración de Nginx: contextos, herencia y parámetros

*Fuentes: Apuntes UT2 · apartados 3-4 · P2.1 Enunciado · apartado 4*

### Contextos y herencia

```
main  (worker_processes, load_module…)
└─ events  (worker_connections)
└─ http   (gzip, server_tokens, log_format… + include /etc/nginx/conf.d/*.conf;)
   └─ server   (un sitio: listen, server_name, root…)
      └─ location   (una ruta concreta)
```

- **Herencia:** una directiva vale en su contexto y en todos los que contiene, salvo que uno interior la redefina. Con `gzip on;` en http y `gzip off;` en el server de la intranet, la intranet no comprime y el resto sí.
- Todo lo que pongas en un fichero de `conf.d/` fuera de un server queda **dentro de http** y lo heredan todos los sitios.
- Los `.conf` de conf.d se incluyen **por orden alfabético**: lo que debe leerse antes (como `log_format`) va en ficheros con prefijo `00-`.
- La imagen oficial **no tiene `sites-enabled/`**. Un sitio se desactiva renombrándolo (por ejemplo, `www.conf.off`) y recargando.

### Parámetros clave

| Directiva | Qué hace |
|---|---|
| `worker_processes auto;` | Un worker por núcleo |
| `worker_connections 1024;` | Conexiones por worker. Máximo aproximado = workers × conexiones (4 núcleos × 1024 = 4096) |
| `server_tokens off;` | Oculta la versión: `Server: nginx` en lugar de `Server: nginx/1.30.4` |
| `client_max_body_size` | Tamaño máximo del cuerpo de la petición. **Por defecto 1m**; si se supera, **413** |
| `autoindex` | Listado de carpetas (off por defecto) |
| `keepalive_timeout`, `sendfile` | Rendimiento de las conexiones y el envío de ficheros |

### Recargar no es reiniciar

```bash
docker compose exec web nginx -t          # comprobar la sintaxis
docker compose exec web nginx -s reload   # aplicar sin cortar conexiones
```

`nginx -s reload` relee **la configuración de Nginx**. Los cambios de **compose.yaml** (puertos, montajes, variables) exigen **recrear el contenedor** con `docker compose up -d`.

---

## 3. Cómo elige Nginx un location

*Fuentes: Apuntes UT2 · apartado 5 · P2.2 Teoría · apartado 4 · P2.3 Teoría · apartado 12*

| Prioridad | Tipo | Ejemplo |
|---|---|---|
| 1 | Coincidencia exacta | `location = /_auth` |
| 2 | Prefijo prioritario (si es el más largo, **ya no se miran las regex**) | `location ^~ /static/` |
| 3 | Expresiones regulares, **la primera que coincida** en el orden del fichero | `location ~ \.php$` · `~*` sin distinguir mayúsculas |
| 4 | El prefijo normal más largo | `location /img/` · `location /` |

**Consecuencias importantes:**

- Con `location /img/` y `location ~* \.png$`, la petición `/img/logo.png` la atiende la **regex**.
- Con `location ^~ /static/` y `location ~ \.php$`, `/static/x.php` la atiende **^~**.
- En un sitio con PHP, **toda zona protegida por prefijo debe llevar `^~`**. Si no, `location /lib/ { deny all; }` no protege `/lib/db.php`, porque lo atiende `~ \.php$` y **lo ejecuta**.
- `location ~ /\. { deny all; }` protege los ficheros ocultos (`.git`, `.env`, `.htpasswd`) también dentro de `/admin/`, porque es una regex y gana a los prefijos normales.

### root y alias

```nginx
location /docs/ { root  /srv/manual; }   # /docs/a.pdf → /srv/manual/docs/a.pdf
location /docs/ { alias /srv/manual/; }  # /docs/a.pdf → /srv/manual/a.pdf
```

- `root` **añade** la URL completa a la ruta; `alias` **sustituye** el prefijo del location.
- Las rutas de `root`, `alias`, `ssl_certificate` o `auth_basic_user_file` son **las del contenedor**, no las de la VM. Si el proyecto monta `./sites:/var/www`, se escribe `root /var/www/estatico;`, nunca `root /home/alumno/…`.

### try_files

- `try_files $uri $uri/ =404;` → busca el fichero, luego la carpeta, y si no existe, 404.
- `try_files $uri $uri/ /index.html;` → para una **SPA**: rutas como `/productos/7` no existen en disco y las resuelve el JavaScript.

---

## 4. Módulos

*Fuentes: Apuntes UT2 · apartado 6 · P2.4 Teoría · apartados 1-3*

- **Estáticos:** compilados dentro de Nginx. `nginx -V` muestra solo lo **añadido** (`--with-…`) o **quitado** (`--without-…`) al compilar. Por eso `gzip`, `access` o `auth_basic` no aparecen y funcionan: vienen de serie.
- **Dinámicos:** ficheros `.so` en `/etc/nginx/modules/`. Se cargan con `load_module modules/ngx_http_image_filter_module.so;`, **solo en el contexto main** (al principio de nginx.conf).
- Si un módulo no viene en la imagen (como **brotli**), se construye una **imagen propia**. `a2enmod` es de Apache, y nada se instala a mano dentro de un contenedor.

### gzip

```nginx
gzip on;
gzip_types text/css application/javascript application/json image/svg+xml;
gzip_min_length 256;
gzip_comp_level 5;
gzip_vary on;
```

- Solo comprime si el cliente envía `Accept-Encoding: gzip`, y responde con `Content-Encoding: gzip`.
- `text/html` va siempre; los demás tipos hay que nombrarlos. **JPEG y PNG no**: ya están comprimidos.
- Nivel de 1 a 9; **5** es un buen equilibrio, porque a partir de ahí apenas se gana y se gasta mucha más CPU.
- `gzip_vary on` añade `Vary: Accept-Encoding`, para que una caché no dé la versión comprimida a quien no la entiende.
- Ahorro típico en texto: **70-80 %**. Ejemplo: de 8164 a 1724 bytes = (8164 − 1724) / 8164 ≈ **79 %**.

### stub_status

```nginx
server {
    listen 127.0.0.1:8080;
    location = /nginx_status { stub_status; }
}
```

- Contadores: `Active connections`, `accepts`, `handled`, `requests`, `Reading`, `Writing`, `Waiting`.
- Normalmente `accepts` = `handled`. Si **handled < accepts**, se agotó `worker_connections`.
- Escucha en **127.0.0.1** y el 8080 **no se publica**: los contadores son internos y solo se consultan desde dentro (el HEALTHCHECK lo usa).

---

## 5. Hosts virtuales

*Fuentes: Apuntes UT2 · apartados 7-8 · P2.1 Enunciado*

Un mismo Nginx atiende varios sitios **por nombre** (lo más habitual), **por IP** o **por puerto**.

1. Nginx filtra primero por **IP y puerto** de la petición (`listen`).
2. Entre esos server, compara la cabecera **Host** con `server_name` en este orden: **nombre exacto → comodín inicial (`*.dpl.test`) → comodín final → expresiones regulares**.
3. Si ninguno coincide, responde el **`default_server`** o, si no hay ninguno, el **primero definido**.

```nginx
server {
    listen 80;
    server_name dpl.test;
    return 301 http://www.dpl.test$request_uri;   # redirección permanente conservando la ruta
}
```

- Sin DNS, el anfitrión resuelve los nombres con su fichero **hosts**: `192.168.56.10 www.dpl.test intranet.dpl.test`.
- Desde la propia VM, pon tú la cabecera: `curl -H "Host: php.ana.dpl.test" http://localhost/`. Con `localhost` a secas responde el default_server.
- Si aparece «Welcome to nginx!» o el sitio equivocado: revisa que conf.d esté montada, que el nombre coincida con `server_name` y que esté en el fichero hosts.
- Un sitio en **otro puerto** (8080) exige publicarlo en compose.yaml (`"8080:8080"`) y recrear con `up -d`.

---

## 6. Nginx y PHP-FPM

*Fuentes: P2.1 Teoría · apartados 10-13 · Apuntes UT2 · apartado 15*

- Nginx **no ejecuta PHP**: le pasa cada `.php` a **PHP-FPM** (otro contenedor) por **FastCGI**. Con Apache existe `mod_php` (imagen `php:8.4-apache`); con Nginx siempre se separan servidor web e intérprete.
- PHP-FPM recibe **la ruta del script** (`SCRIPT_FILENAME`) y abre el fichero **en su propio contenedor**. Por eso la web debe estar montada **en la misma ruta en web y en php**. Si no, «File not found.».
- El servicio php **no publica puertos**: solo lo necesita web, por la red interna.

```nginx
location ~ \.php$ {
    try_files $uri =404;                 # si no existe, 404 sin molestar a PHP
    fastcgi_pass php:9000;               # nombre del servicio
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

- Sin ese bloque, el navegador **descarga** el .php o se ve su código como texto.

### Subir ficheros: dos puertas, dos límites

| Puerta | Directiva | Por defecto | Si se supera |
|---|---|---|---|
| Nginx | `client_max_body_size` | **1 MB** | **413**, la petición no llega a PHP |
| PHP | `upload_max_filesize` / `post_max_size` | **2 MB** / 8 MB | La página carga (200), pero PHP rechaza el fichero |

- Los límites de PHP van en un `.ini` montado en `/usr/local/etc/php/conf.d/`. Se comprueban con `docker compose exec php php -i | grep upload_max`.
- La petición pasa **primero por Nginx**: con los dos límites a 10 MB, un fichero de 12 MB lo frena Nginx con 413.

---

## 7. Control de acceso por IP

*Fuentes: Apuntes UT2 · apartado 9 · P2.2 Teoría · apartados 1-3 · P2.2 Enunciado*

- **Controlar el acceso no es autenticar.** Por IP → **403**. Autenticación → **401**. Autorización («ya sé quién eres: ¿puedes hacer esto?») → la aplicación, normalmente 403.
- `allow` y `deny` se evalúan **en orden** y se aplica **la primera regla que coincide**, no la más específica.

```nginx
location /admin/ {
    deny  192.168.56.66;      # este equipo → 403
    allow 192.168.56.0/24;    # el resto de la red → pasa
    deny  all;                # todos los demás → 403
}
```

- **Errores típicos:** poner `deny all;` primero (no entra nadie) u olvidar el `deny all;` final (**entran todos**: si ninguna regla coincide, Nginx deja pasar).
- `/24` = las 256 direcciones que empiezan por 192.168.56. `allow 192.168.56.1;` = solo ese equipo.
- **¿Con qué IP llega la petición?** La del **último salto**:
  - Desde el anfitrión, Docker conserva la IP de origen (**192.168.56.1**).
  - Desde la propia VM (`curl localhost`), la petición entra por la **puerta de enlace de la red de Docker (172.18.0.1 o similar)**. Por eso desde la VM recibes 403 y desde el anfitrión entras.
  - Con un **proxy o balanceador** delante, todas llegan con la IP del proxy. Hay que usar el módulo **realip** con `X-Forwarded-For`.
- Antes de escribir una regla, **mira en el log con qué IP llega** la petición.
- En el log de errores, una denegación aparece como `access forbidden by rule, client: 172.18.0.1`.

---

## 8. Autenticación básica

*Fuentes: Apuntes UT2 · apartado 10 · P2.2 Teoría · apartados 5-8 y 11 · P2.2 Enunciado*

### El diálogo del 401

1. `GET /informes/` sin credenciales
2. ← **401** + `WWW-Authenticate: Basic realm="Informes"`
3. `GET /informes/` + `Authorization: Basic YW5hOkxhbnphcm90ZTIwMjY=`
4. ← **200**

- El navegador **repite `Authorization` en cada petición**: no hay sesión, ni cookie, ni «cerrar sesión», ni caducidad.
- `YW5h…` es `usuario:contraseña` en **Base64**: **codificado, no cifrado**. Se lee con `base64 -d`. Por eso solo se usa con **HTTPS**.

### El fichero de contraseñas

```bash
docker run --rm httpd:2.4-alpine htpasswd -nb ana 'Lanzarote2026' >  nginx/auth/.htpasswd
docker run --rm httpd:2.4-alpine htpasswd -nb luis 'OtraClave'     >> nginx/auth/.htpasswd
sudo chgrp 101 nginx/auth/.htpasswd && chmod 640 nginx/auth/.htpasswd
```

- `>` crea o **sobrescribe** el fichero; `>>` **añade**.
- `-n` escribe la línea en pantalla en lugar de en un fichero. `-b` toma la contraseña de la orden, que queda en el **historial**. En un servidor real se usa `htpasswd -n ana`, que la pide sin mostrarla.
- Cada línea es `usuario:$algoritmo$sal$resumen`. La **sal** hace distintos los resúmenes de dos contraseñas iguales.
- Grupo **101** = usuario nginx del contenedor. Con **640**, el propietario lee y escribe, el grupo 101 lee y el resto nada.
- El fichero va en `nginx/auth/` (montado en solo lectura en `/etc/nginx/auth`), **nunca en la carpeta del sitio**, que se puede pedir por URL.
- Nginx **lee el fichero en cada petición**: dar de alta un usuario no exige recargar. Añadir el **montaje** en compose.yaml sí exige `up -d`.

```nginx
location ^~ /informes/ {
    auth_basic "Informes";
    auth_basic_user_file /etc/nginx/auth/.htpasswd;
}
location ^~ /informes/publico/ { auth_basic off; }   # corta la herencia
```

### Qué dice el log de errores

| Situación | Código | Log de errores |
|---|---|---|
| Contraseña incorrecta | 401 | `password mismatch` |
| Usuario que no existe | 401 | `user "x" was not found` |
| Nginx no puede leer el fichero (permisos) | **500** | `failed (13: Permission denied)` |
| El fichero no existe | **403** | `failed (2: No such file or directory)` |

- En el log de acceso, el usuario autenticado aparece en el **tercer campo**: `192.168.56.1 - ana [16/Nov/2026:09:58:03 …] "GET /informes/ HTTP/1.1" 200`.
- Si el navegador ya no pide la contraseña tras cambiar el .htpasswd, es que la recuerda: usa una ventana privada o curl.

---

## 9. satisfy y limitación de intentos

*Fuentes: Apuntes UT2 · apartado 10 · P2.2 Teoría · apartados 9-10*

### satisfy

| | IP permitida + contraseña OK | IP permitida, sin credenciales | IP no permitida, sin credenciales | IP no permitida + contraseña OK |
|---|---|---|---|---|
| `satisfy all` (por defecto) | 200 | **401** | **403** | **403** |
| `satisfy any` | 200 | **200** | **401** | **200** |

- `all`: hacen falta las dos condiciones. `any`: basta con una.

### limit_req

```nginx
limit_req_zone $binary_remote_addr zone=acceso:10m rate=5r/m;   # en http
location ^~ /admin/ {
    limit_req zone=acceso burst=3 nodelay;
    limit_req_status 429;
}
```

- Con `burst=3 nodelay`, pasan **4** peticiones seguidas (una más la ráfaga de 3) y la quinta se rechaza.
- Rechazo: **429 Too Many Requests** con `limit_req_status 429;`; **sin esa línea, 503**.
- En el log: `limiting requests, excess: … by zone "acceso"`.

---

## 10. MariaDB, volúmenes y Dockerfile

*Fuentes: P2.3 Teoría · apartados 1-7 · P2.3 Enunciado*

### El servicio db

```yaml
db:
  image: mariadb:11.4
  environment:
    MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
    MARIADB_DATABASE: ${MARIADB_DATABASE}
    MARIADB_USER: ${MARIADB_USER}
    MARIADB_PASSWORD: ${MARIADB_PASSWORD}
  volumes:
    - datos_db:/var/lib/mysql
    - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
  healthcheck: …
volumes:
  datos_db:        # sin sangría, al nivel de services
```

- MariaDB habla el **mismo protocolo que MySQL** (puerto **3306**): una aplicación escrita para una funciona con la otra.
- **db no publica puertos.** Una base de datos accesible desde fuera es un fallo de seguridad muy habitual.
- La aplicación usa **su propio usuario** (`MARIADB_USER`), con permisos solo sobre su base, **nunca root**.
- `${…}` → Compose toma el valor de **.env**. Así compose.yaml se comparte sin secretos. `.env` **no se sube a Git**.

### El primer arranque

- Las variables `MARIADB_*` e `init.sql` **solo se aplican cuando el volumen de datos está vacío**.
- Cambias `init.sql` o la contraseña de `.env` y haces `up -d` → **no cambia nada** («Access denied» si cambiaste la contraseña). Hace falta `down -v` + `up -d`.
- `down` conserva el volumen (y las filas que añadiste a mano). `down -v` lo vacía, y al arrancar vuelve a ejecutarse `init.sql`.
- Lo que no está en un fichero no existe: si tu usuario no está en init.sql, desaparece en una base nueva.

### healthcheck y depends_on

- Un contenedor **Up** no significa que su programa ya atienda.
- `depends_on` sencillo solo **ordena el arranque**. `condition: service_healthy` **espera a que db esté lista**.
- Con `interval: 5s` y `retries: 20`, tarda unos **100 s** en declararse unhealthy si nunca responde.

### El Dockerfile de PHP

```dockerfile
FROM php:8.4-fpm-alpine
RUN docker-php-ext-install pdo_mysql
```

- `RUN` se ejecuta **al construir la imagen** y su resultado queda guardado en ella.
- Instalar la extensión con `docker compose exec` funciona, pero **se pierde al recrear** el contenedor.
- En compose.yaml: `build: ./php` (dónde está el Dockerfile) e `image: p23-ana-php` (nombre de la imagen construida).
- Aplicar cambios del Dockerfile: `docker compose up -d --build`. Después, `nginx -s reload` en web, porque php es un contenedor nuevo y Nginx guardaba la IP antigua (si no, 502).

### PHP se conecta

```php
$pdo = new PDO('mysql:host=db;dbname=' . getenv('DB_NAME'), getenv('DB_USER'), getenv('DB_PASS'));
$st = $pdo->prepare('SELECT … FROM usuarios WHERE usuario = ?');
$st->execute([$usuario]);
```

- `host=db` = nombre del servicio. Ni localhost ni una IP.
- La contraseña viaja: **.env** → `DB_PASS: ${MARIADB_PASSWORD}` en compose.yaml → variable de entorno → `getenv('DB_PASS')`. En ningún fichero PHP hay contraseñas.
- **Consultas preparadas** (`?`) para evitar la **inyección SQL**: el dato viaja aparte y nunca se interpreta como SQL.
- `getaddrinfo for db failed` → el servicio no se llama db o `DB_HOST` no vale db.

---

## 11. Contraseñas, sesiones y auth_request

*Fuentes: P2.3 Teoría · apartados 8-12 · P2.3 Enunciado*

### Cómo se guarda una contraseña

```
$2y$12$W1arFLXx5T37afcI22ncLO…
 │   │  └ sal (22 caracteres) + resumen
 │   └ coste: 2^12 vueltas
 └ algoritmo: bcrypt
```

- `password_hash()` genera una **sal al azar**: dos usuarios con la misma contraseña tienen hashes distintos. El hash mide **60 caracteres**; si mide 59, se pegó incompleto.
- `password_verify()` lee del propio hash el algoritmo, el coste y la sal.
- **bcrypt es lento a propósito**: probar millones de contraseñas se vuelve inviable. MD5 y SHA-1 son rápidos y no sirven.
- El formulario responde **igual** si falla el usuario o la contraseña, para no revelar qué usuarios existen.

### Sesiones y cookies

- La cookie (`INTRANET=…`) lleva **solo un identificador al azar**. Los datos de la sesión están en un **fichero del contenedor php** (`/tmp/sess_…`). Si se recrea el contenedor, se pierden todas las sesiones.
- Atributos: **HttpOnly** (JavaScript no puede leerla) · **Secure** (solo por HTTPS; falta en el laboratorio, que va por HTTP) · **SameSite=Lax** (no se envía en peticiones lanzadas desde otros sitios).
- curl: `-c cookies.txt` guarda las cookies que envía el servidor; `-b cookies.txt` las devuelve.

| | Autenticación básica | Formulario con sesión |
|---|---|---|
| Quién comprueba | Nginx, contra .htpasswd | La aplicación, contra la base de datos |
| Qué viaja en cada petición | Usuario y contraseña | Un identificador de sesión |
| Cerrar sesión, caducidad | No | Sí |
| Para qué | Zonas técnicas con pocos usuarios | Usuarios de verdad |

### auth_request: Nginx pregunta a PHP

Los PDF, imágenes o HTML de `/docs/` los sirve **Nginx directamente**: PHP no interviene y no puede comprobar la sesión.

```nginx
location ^~ /docs/ {
    auth_request /_auth;
    error_page 401 = @login;
}
location = /_auth {
    internal;                              # desde fuera: 404
    fastcgi_pass php:9000;
    fastcgi_pass_request_body off;         # le bastan las cabeceras (la cookie)
    fastcgi_param CONTENT_LENGTH "";
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME /var/www/intranet/lib/auth.php;
}
location @login { return 302 /login.php; }
```

**El contrato** de la respuesta del script:

| Responde | Nginx hace |
|---|---|
| 2xx (por ejemplo 204) | Sirve el fichero |
| 401 / 403 | Lo traslada al cliente (con `error_page 401 = @login`, el 401 se convierte en 302 al formulario) |
| Cualquier otro | **500** (`auth request unexpected status`) |

- Un usuario con sesión pide `/docs/`: PHP recibe **una** petición (la subpetición a /_auth, responde 204) y el fichero lo sirve Nginx.
- Con un rol insuficiente (`ROL_REQUERIDO admin`), el script responde 403: eso ya es **autorización**.

---

## 12. Certificados y CA propia

*Fuentes: Apuntes UT2 · apartados 11-12 · P2.4 Teoría · apartados 4-6 · P2.4 Enunciado*

### Qué comprueba el navegador

1. Que la **firma lleve a una CA de su almacén** (cadena de confianza).
2. Que el **nombre** del sitio esté en el certificado, en el campo **SAN** (`subjectAltName`), no en el CN.
3. Que esté **dentro de sus fechas**.

Además, el servidor demuestra en el saludo TLS que tiene la clave privada.

### Una CA propia, paso a paso (en `~/pki`, fuera del proyecto)

```bash
# 1. La CA: clave y certificado autofirmado a la vez, válido 10 años
openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=Dragos Studio CA"
# 2. El servidor: su clave y la petición de firma (CSR)
openssl req -newkey rsa:2048 -nodes -keyout dpl.test.key \
  -out dpl.test.csr -subj "/CN=www.dpl.test"
echo "subjectAltName=DNS:dpl.test,DNS:*.dpl.test" > san.ext
# 3. La CA firma la CSR y añade el SAN: certificado del servidor, válido un año
openssl x509 -req -in dpl.test.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -sha256 -extfile san.ext -out dpl.test.crt
# 4. Comprobar
openssl verify -CAfile ca.crt dpl.test.crt
openssl x509 -in dpl.test.crt -noout -subject -issuer -dates -ext subjectAltName
```

- **CSR**: petición de firma con la clave pública y los nombres. **No es secreta.**
- **SAN**: `subjectAltName=DNS:ana.dpl.test,DNS:*.ana.dpl.test`. Un comodín cubre **exactamente un nivel**: `*.ana.dpl.test` vale para `intranet.ana.dpl.test`, pero **no** para `ana.dpl.test` ni para `a.b.ana.dpl.test`.
- `openssl x509 -noout -subject -issuer -dates -ext subjectAltName` muestra nombres y fechas. Si `subject` = `issuer`, es **autofirmado**. Si el issuer es tu CA, lo firmó tu CA.

### Dónde vive cada fichero

| Fichero | Dónde | Se comparte |
|---|---|---|
| `ca.key` | Solo en `~/pki` | **Nunca.** Quien la tenga emite certificados en los que confían tus equipos |
| `ca.crt` | En cada cliente (almacén de confianza) y en `certs/` | Sí |
| `servidor.key` | `certs/`, permisos 600, montada en el contenedor | Nunca: ni Git, ni imagen, ni correo |
| `servidor.crt` | `certs/` | Sí |

- **Instalar la CA en el anfitrión:** `sudo cp ca.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates`. **Firefox usa su propio almacén**: hay que importarla en Ajustes ▸ Privacidad y seguridad ▸ Certificados.
- **Autofirmado frente a CA propia:** el autofirmado se firma a sí mismo y ningún navegador lo reconoce. El de la CA propia funciona en todos los equipos donde instales `ca.crt`.

### Let's Encrypt con certbot

- Necesita un **dominio real** al que se llegue desde Internet. `.test` está reservado para pruebas y **nunca existirá**.
- **Reto HTTP-01:** certbot deja un token en `./certbot/www`, y Nginx lo sirve por el **80** en `/.well-known/acme-challenge/`. Los dos contenedores comparten esa carpeta.
- En Nginx: `ssl_certificate …/fullchain.pem;` (certificado + intermedia) y `ssl_certificate_key …/privkey.pem;`.
- **Renovación:** `30 3 * * 1 … certbot renew -q && … nginx -s reload` → **los lunes a las 3:30** (minuto, hora, día del mes, mes, día de la semana).

---

## 13. HTTPS bien configurado

*Fuentes: Apuntes UT2 · apartado 13 · P2.4 Teoría · apartados 7-9 · P2.4 Enunciado*

### Del 80 al 443

```nginx
server {                                   # redireccion.conf
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;   # conserva nombre, ruta y parámetros
}
server {
    listen 443 ssl;
    http2 on;                               # desde Nginx 1.25.1, directiva propia
    server_name www.ana.dpl.test;
    include snippets/tls.conf;              # solo en contexto server
}
```

- La redirección es un server **aparte**: atiende cualquier nombre por HTTP y no se olvida ningún sitio. Los sitios ya no escuchan en el 80.
- **Bucle de redirecciones:** queda un `listen 80` en algún sitio o algo redirige a `http://`.
- **SNI:** con varios sitios en el 443, el cliente envía el nombre **en claro** en el saludo TLS y así Nginx sabe qué certificado usar antes de descifrar nada.
- **ALPN:** negocia el protocolo de aplicación en el saludo. `ALPN: server accepted h2` = HTTP/2.
- Añadir el 443 y los montajes de certs/ y snippets/ en compose.yaml → `docker compose up -d`.

### Versiones y cifrados

- Perfil **intermedio** de Mozilla: `ssl_protocols TLSv1.2 TLSv1.3;` (fuera SSLv3, TLS 1.0 y 1.1).
- `ECDHE-…`: cada sesión tiene su propia clave → **secreto perfecto hacia delante**. Con `TLS_RSA_…`, quien robe la clave del servidor descifra todo lo grabado.
- **GCM** y **CHACHA20-POLY1305** cifran y autentican a la vez (**AEAD**). `_CBC_SHA` es el modo antiguo.
- Se comprueba con `nmap --script ssl-enum-ciphers -p 443` o `testssl.sh`. Con el snippet, TLS 1.2 pasa de más de 20 cifrados a unos pocos ECDHE con GCM o CHACHA20.

### HSTS

```nginx
add_header Strict-Transport-Security "max-age=300" always;
```

- Obliga al navegador a usar HTTPS durante `max-age` segundos, **aunque quites la cabecera**. No tiene marcha atrás inmediata.
- `63072000` s = **2 años**. Si después rompes el certificado, los usuarios **no podrán entrar ni aceptar el aviso** durante ese tiempo.
- Por eso se empieza con valores cortos (300 s = 5 minutos).

---

## 14. Cabeceras de seguridad

*Fuentes: Apuntes UT2 · apartado 14 · P2.4 Teoría · apartado 10*

| Cabecera | Protege de |
|---|---|
| `X-Frame-Options: SAMEORIGIN` | Clickjacking: que otra web cargue la tuya en un marco |
| `X-Content-Type-Options: nosniff` | Que el navegador «adivine» el tipo de un fichero |
| `Referrer-Policy: strict-origin-when-cross-origin` | Filtrar rutas internas a otros sitios |
| `Permissions-Policy: camera=()…` | Uso de cámara, micrófono, etc. |
| `Content-Security-Policy: default-src 'self'` | XSS: solo carga recursos del propio sitio y en ficheros aparte; nada escrito dentro del HTML |
| `Strict-Transport-Security` | Que se entre por HTTP |

- Van en un **snippet** (`snippets/seguridad.conf`) que cada server incluye, con `always` para que salgan también en las respuestas de error.
- `location ~ /\. { deny all; }` → nunca se sirven `.git`, `.env` ni `.htpasswd`.

### La trampa de add_header

**Si un location define una sola `add_header`, deja de heredar TODAS las del server.** Añadir `add_header Cache-Control "no-store";` en `/docs/` hace que esa zona pierda HSTS, X-Frame-Options y las demás. Solución: volver a poner `include snippets/seguridad.conf;` en ese location.

### La CSP y el informe de GoAccess

- Con `default-src 'self'`, el informe HTML de GoAccess (que lleva el JavaScript y el CSS dentro) se queda en blanco: solo se ve «Dashboard».
- Se relaja la CSP **solo** en `location ^~ /informes/` (con `'unsafe-inline'` y `'unsafe-eval'`), que además está protegido con contraseña. Por eso la CSP no va en el snippet: así se puede cambiar en un bloque sin tocar las demás.

---

## 15. Nginx como proxy de aplicaciones

*Fuentes: Apuntes UT2 · apartado 15*

```nginx
location / {
    proxy_pass http://app:3000;                       # nombre del servicio, no 127.0.0.1
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;       # sin ella, la app genera enlaces http://
    proxy_set_header Upgrade $http_upgrade;           # WebSockets
    proxy_set_header Connection "upgrade";
}
```

- Dentro del contenedor web, **127.0.0.1 es el propio web**; la app está en otro contenedor que Docker resuelve por su nombre.
- `host not found in upstream "app"` → el servicio app no existe o está mal escrito en compose.yaml (o falta en depends_on). Nginx comprueba los upstream al arrancar.
- `client_max_body_size 20m;` para subidas grandes.
- **SPA:** `try_files $uri $uri/ /index.html;`.

---

## 16. Imagen propia de Nginx

*Fuentes: Apuntes UT2 · apartado 16 · P2.4 Teoría · apartados 13-14 · P2.4 Enunciado*

```dockerfile
FROM nginx:1.30-alpine
RUN rm /etc/nginx/conf.d/default.conf          # al copiar (no montar) conf.d, se quedaría
COPY nginx/conf.d/   /etc/nginx/conf.d/
COPY nginx/snippets/ /etc/nginx/snippets/
COPY sites/          /var/www/
HEALTHCHECK --interval=30s CMD wget -qO- http://127.0.0.1:8080/nginx_status || exit 1
```

- **Dentro de la imagen:** configuración y sitios. **Montado desde compose.yaml:** `./certs` (secretos), `./nginx/auth` (contraseñas) y `./logs` (los escribe Nginx).
- Los certificados **no entran en la imagen**: quien la descargue tendría la clave. `ls /etc/nginx/ssl` en la imagen debe dar «No such file or directory».
- **HEALTHCHECK** falla → el contenedor pasa a **(unhealthy)** y el orquestador puede reiniciarlo o dejar de enviarle tráfico. Se investiga con `docker inspect --format '{{json .State.Health}}' p24-ana-web-1`. Causa típica: falta `status.conf` o no escucha en 127.0.0.1:8080.
- **Ventaja:** el servidor de destino solo descarga y arranca. **Inconveniente:** cada cambio exige reconstruir (`up -d --build`). Cambiar index.html y recargar **no** se nota. Para probar, montajes; para desplegar, imagen.
- **Varias etapas (SPA):** una etapa con Node compila y la imagen final solo lleva Nginx y los ficheros generados: más pequeña y con menos superficie de ataque.
- **Plantillas:** `/etc/nginx/templates/*.template` con `server_name ${DOMINIO};`. Al arrancar se sustituyen las variables de entorno: la misma imagen sirve en pruebas y en producción.

### Git y secretos

- `.gitignore` desde el primer día: `certs/`, `nginx/auth/`, `certbot/`, `logs/`, `.env`. La configuración (`nginx/conf.d/`) **sí** va a Git.
- Una regla por línea; los comentarios, **en su propia línea** (un `#` en mitad de una línea forma parte del patrón).
- Si un secreto entró en un commit, **cámbialo**: sigue en el historial aunque lo borres.

---

## 17. Logs, análisis y observabilidad

*Fuentes: Apuntes UT2 · apartados 18-20 · P2.4 Teoría · apartados 11-12*

- En la imagen oficial, `access.log` y `error.log` son **enlaces a la salida estándar**: se ven con `docker compose logs -f web`. Al montar `./logs`, pasan a ser ficheros de la VM.
- Un log por sitio: `access_log /var/log/nginx/www.access.log dpl;`.

### Formato «dpl»

```nginx
log_format dpl '$remote_addr - $remote_user [$time_local] "$request" '
               '$status $body_bytes_sent "$http_referer" "$http_user_agent" '
               'rt=$request_time urt=$upstream_response_time';
```

- `rt` = tiempo total. `urt` = lo que tardó la aplicación (PHP).
- `rt` y `urt` altos → la lenta es la **aplicación**. Solo `rt` alto → la red o el cliente. `urt=-` → no intervino la aplicación (Nginx sirvió un fichero, redirigió o rechazó).
- `unknown log format "dpl"` → el `log_format` debe leerse antes que los sitios: fichero `00-logformat.conf`.

### Analizar con awk

| Campo (separando por espacios) | Contenido |
|---|---|
| `$1` | IP |
| `$3` | Usuario autenticado |
| `$7` | Ruta pedida |
| `$9` | Código de estado |
| `awk -F'"' '{print $6}'` | Navegador (User-Agent) |

```bash
awk '{print $9}' www.access.log | sort | uniq -c | sort -rn          # peticiones por código
grep ' 401 ' f | awk '{print $1, $3}' | sort | uniq -c                # quién prueba contraseñas
```

- **logrotate:** rota los ficheros y en `postrotate` ejecuta `docker compose exec -T web nginx -s reopen`, para que Nginx abra ficheros nuevos.
- **GoAccess:** genera un informe HTML. Debe quedar en una zona **protegida**, porque revela IP, rutas internas y errores.
- **Alloy → Loki → Grafana:** Alloy lee y envía; Loki almacena y se consulta con **LogQL** (`{job="nginx"} |= " 404 "`); Grafana muestra paneles y alertas. Alternativa: Elastic Stack (Filebeat → Elasticsearch → Kibana).

---

## 18. Nube, documentación y checklist

*Fuentes: Apuntes UT2 · apartados 17 y 21-23*

### En la nube

- Grupo de seguridad: **22 solo desde tu IP**; 80 y 443 abiertos a todo el mundo.
- **Docker se salta ufw:** un puerto publicado como `"3001:3000"` es accesible desde Internet aunque ufw lo cierre. Publícalo en `"127.0.0.1:3001:3000"` o no lo publiques.
- Si el TLS termina en un **balanceador gestionado**, Nginx ve la IP del balanceador: hay que fiarse de `X-Forwarded-For` y `X-Forwarded-Proto` (realip). Si no, fallan los logs, las reglas allow/deny y las redirecciones.

### Infraestructura como código

Reconstruir el servidor en otra máquina = `git clone` + crear lo que no está en Git (certs/, nginx/auth/…) + `docker compose up -d`.

### Checklist de un servidor web seguro

- Imagen con **versión fijada**, nunca `latest`.
- Montajes en **solo lectura**, salvo los logs.
- **Solo web publica puertos**; app, php y db, en la red interna.
- Contraseñas en hash, con permisos **640** y grupo **101**. Claves con permisos **600**.
- HTTPS con TLS 1.2/1.3, HSTS, cabeceras de seguridad y `server_tokens off`.
- Ficheros ocultos denegados. Secretos fuera de Git y de la imagen.

---

## Tabla de códigos HTTP de la unidad

| Código | Cuándo aparece en la UT2 |
|---|---|
| **200** | Todo bien. También cuando PHP rechaza un fichero que Nginx dejó pasar |
| **204** | El script de auth_request autoriza (sin cuerpo) |
| **301** | Redirección permanente (HTTP→HTTPS, dpl.test→www) |
| **302** | Redirección al formulario de login |
| **401** | Falta autenticarse o la contraseña no coincide (`WWW-Authenticate`) |
| **403** | IP no permitida, `deny`, rol insuficiente o fichero de contraseñas inexistente |
| **404** | El recurso no existe, `try_files … =404`, o pedir un location `internal` |
| **413** | El cuerpo supera `client_max_body_size` |
| **429** | Límite de intentos con `limit_req_status 429` |
| **500** | Nginx no puede leer el .htpasswd, o auth_request recibe un código inesperado |
| **502** | Nginx no llega a la aplicación (PHP caído, o IP antigua tras recrear php) |
| **503** | Límite de intentos **sin** `limit_req_status` |
| **504** | La aplicación tarda más que el tiempo de espera |

## Qué orden aplica cada cambio

| Has cambiado… | Orden |
|---|---|
| Un `.conf` de Nginx | `docker compose exec web nginx -t` y `nginx -s reload` |
| Una página HTML montada | Nada: se ve al recargar el navegador |
| Una página HTML **dentro de una imagen propia** | `docker compose up -d --build` |
| compose.yaml (puertos, montajes, variables) | `docker compose up -d` |
| Un Dockerfile | `docker compose up -d --build` |
| Un `.ini` de PHP ya montado | `docker compose restart php` |
| El .htpasswd | Nada: se lee en cada petición |
| `init.sql` o las variables `MARIADB_*` | `docker compose down -v` + `up -d` (¡borra los datos!) |
| Recreaste php | `nginx -s reload` en web |

## Mitos frecuentes

| Mito | Realidad |
|---|---|
| «docker compose down borra mis ficheros» | Borra contenedores y red; los montajes no se tocan. `down -v` sí borra volúmenes |
| «En allow/deny gana la regla más específica» | Gana **la primera que coincide** |
| «Base64 cifra la contraseña» | Solo la codifica |
| «Cambio init.sql, reinicio y listo» | Solo se ejecuta con el volumen vacío |
| «La cookie guarda mi usuario» | Solo lleva un identificador; los datos están en el servidor |
| «Con el candado, la web es segura» | Solo indica que la conexión va cifrada con alguien que tiene un certificado válido |
| «Una add_header en un location se suma a las del server» | Las sustituye todas |
| «gzip no aparece en nginx -V, así que no está» | Viene de serie; nginx -V solo muestra lo añadido o quitado |
| «Recargar Nginx aplica los cambios de compose.yaml» | Hay que recrear con `up -d` |

---

# Parte 2 · Preguntas resueltas

Intenta responder cada pregunta antes de abrir **Ver respuesta**. Están agrupadas por el documento del que salen; la fuente exacta va dentro de cada respuesta.

| Bloque | Preguntas |
|---|---|
| [Apuntes UT2 · Implantación de aplicaciones en servidores web](#apuntes-ut2--implantación-de-aplicaciones-en-servidores-web) | 65 |
| [P2.1 · Teoría · Nginx y PHP en Docker](#p21--teoría--nginx-y-php-en-docker) | 20 |
| [P2.1 · Enunciado · Mi primer servidor en contenedores](#p21--enunciado--mi-primer-servidor-en-contenedores) | 16 |
| [P2.2 · Teoría · Control de acceso y autenticación básica](#p22--teoría--control-de-acceso-y-autenticación-básica) | 23 |
| [P2.2 · Enunciado · Zona privada: quién entra](#p22--enunciado--zona-privada-quién-entra) | 15 |
| [P2.3 · Teoría · Nginx, PHP y MariaDB en Docker](#p23--teoría--nginx-php-y-mariadb-en-docker) | 26 |
| [P2.3 · Enunciado · Usuarios en una tabla](#p23--enunciado--usuarios-en-una-tabla) | 22 |
| [P2.4 · Teoría · Módulos, HTTPS, logs e imagen propia](#p24--teoría--módulos-https-logs-e-imagen-propia) | 30 |
| [P2.4 · Enunciado · De laboratorio a producción](#p24--enunciado--de-laboratorio-a-producción) | 22 |

---

## Apuntes UT2 · Implantación de aplicaciones en servidores web

#### 1. Has cambiado un fichero de `nginx/conf.d/` y, en otra ocasión, has añadido un montaje nuevo en `compose.yaml`. ¿Qué aplicas en cada caso?

- **A)** Los dos con `docker compose exec web nginx -s reload`, que relee también compose.yaml.
- **B)** conf.d: `docker compose up -d`; el montaje: `nginx -s reload` dentro del contenedor.
- **C)** conf.d: `exec web nginx -t` y `nginx -s reload`; el montaje: `docker compose up -d`.
- **D)** Los dos con `docker compose restart web`, que aplica cualquier cambio sin cortar conexiones.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** conf.d: `exec web nginx -t` y `nginx -s reload`; el montaje: `docker compose up -d`.

Recargar no es reiniciar: `reload` relee la configuración de Nginx; los cambios de compose.yaml (puertos, montajes) exigen recrear el contenedor con `up -d`.

*Fuente: Apuntes UT2 · apartado 2*

</details>

#### 2. Montas `./nginx/nginx.conf:/etc/nginx/nginx.conf:ro` sin haber creado antes el fichero en la VM. ¿Qué ocurre?

- **A)** El contenedor arranca, pero el montaje no se puede editar desde la VM.
- **B)** Docker copia el nginx.conf de la imagen a la VM y arranca con él.
- **C)** Nginx arranca sin configuración y responde 404 a todas las peticiones.
- **D)** Docker crea una carpeta vacía en su lugar y Nginx no arranca.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Docker crea una carpeta vacía en su lugar y Nginx no arranca.

Por eso se copia antes la configuración de la imagen con `docker run --rm nginx:1.30-alpine cat …`.

*Fuente: Apuntes UT2 · apartado 2*

</details>

#### 3. `docker compose up -d` falla con «Bind for 0.0.0.0:80 failed: port is already allocated». ¿Cuál es la causa más probable en la VM de clase?

- **A)** El usuario nginx (UID 101) no puede abrir puertos por debajo del 1024.
- **B)** El montaje ./logs no es de solo lectura y Docker bloquea los puertos.
- **C)** Sigue activo el Nginx de la UT1 (u otro contenedor) en el puerto 80.
- **D)** Hay un error de sintaxis en conf.d/www.conf y Docker no publica el puerto.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Sigue activo el Nginx de la UT1 (u otro contenedor) en el puerto 80.

Es un error de la capa Docker. Solución del paso 1: `sudo systemctl disable --now nginx`.

*Fuente: Apuntes UT2 · apartado 2*

</details>

#### 4. `docker compose ps` muestra el servicio web en estado **Restarting** una y otra vez. ¿Qué haces primero?

- **A)** `sudo systemctl restart docker`, porque el motor se ha quedado bloqueado.
- **B)** `docker compose exec web nginx -s reload`, para forzar que arranque.
- **C)** Borrar la carpeta logs/, porque está llena y Nginx no puede escribir en ella.
- **D)** `docker compose logs web`, para leer por qué Nginx no arranca.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** `docker compose logs web`, para leer por qué Nginx no arranca.

Con el contenedor reiniciándose no puedes hacer `exec`: los motivos están en la salida que guarda Docker.

*Fuente: Apuntes UT2 · apartado 2*

</details>

#### 5. Pones `gzip on;` en el contexto `http` y `gzip off;` dentro del `server` de intranet.dpl.test. ¿Qué ocurre?

- **A)** Intranet no comprime; el resto sí, porque heredan el gzip on de http.
- **B)** Nginx da error en nginx -t, porque una directiva no puede aparecer dos veces.
- **C)** Ningún sitio comprime, porque el gzip off de un server afecta a todo http.
- **D)** Todos comprimen, porque la directiva de http tiene prioridad sobre la del server.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Intranet no comprime; el resto sí, porque heredan el gzip on de http.

Herencia: una directiva vale en su contexto y en los que contiene, salvo que uno interior la redefina.

*Fuente: Apuntes UT2 · apartado 3*

</details>

#### 6. En la imagen oficial de Nginx no existe `sites-enabled/`. ¿Cómo se desactiva el sitio `www.conf` sin perder su configuración?

- **A)** Moviéndolo a `nginx/snippets/`, que no se incluye nunca.
- **B)** Renombrándolo, por ejemplo a `www.conf.off`, y recargando.
- **C)** Quitando su enlace de `/etc/nginx/sites-enabled/` y recargando.
- **D)** Añadiendo `disable;` al principio de su server y ejecutando nginx -t.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Renombrándolo, por ejemplo a `www.conf.off`, y recargando.

La última línea de http es `include /etc/nginx/conf.d/*.conf;`.

*Fuente: Apuntes UT2 · apartado 3*

</details>

#### 7. Un servidor tiene 4 núcleos, `worker_processes auto;` y `worker_connections 1024;`. ¿Cuántas conexiones simultáneas podrá atender, aproximadamente?

- **A)** 1024
- **B)** 4096
- **C)** 4
- **D)** 256

<details><summary>Ver respuesta</summary>

**Respuesta: B)** 4096

Con `auto` hay un worker por núcleo (4), y el máximo aproximado es workers × conexiones = 4 × 1024.

*Fuente: Apuntes UT2 · apartado 4*

</details>

#### 8. `curl -sI http://192.168.56.10 | grep Server` devuelve `Server: nginx/1.30.4`. ¿Qué directiva cambias para que no se vea la versión, y dónde?

- **A)** `autoindex off;` en el location / de cada uno de los sitios.
- **B)** `add_header Server nginx;` en el snippet de cabeceras de seguridad.
- **C)** `server_tokens off;` en el contexto http de nginx.conf.
- **D)** `server_name _;` en el bloque server marcado como default_server.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `server_tokens off;` en el contexto http de nginx.conf.

Después: `nginx -t`, `nginx -s reload` y comprobar que sale solo `Server: nginx`.

*Fuente: Apuntes UT2 · apartado 4*

</details>

#### 9. Un usuario intenta subir un vídeo de 8 MB a una aplicación detrás de Nginx sin ningún ajuste. ¿Qué recibe?

- **A)** 400 Bad Request: Nginx no admite subidas de vídeo sin un módulo dinámico.
- **B)** 504 Gateway Timeout: la subida tarda más de los 60 s de proxy_read_timeout.
- **C)** 502 Bad Gateway: la aplicación cierra la conexión al recibir tanto contenido.
- **D)** 413 Request Entity Too Large: client_max_body_size vale 1m por defecto.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 413 Request Entity Too Large: client_max_body_size vale 1m por defecto.

La app del apartado 15 lo sube a 20m.

*Fuente: Apuntes UT2 · apartados 4 y 15*

</details>

#### 10. Hay tres bloques: `location ^~ /static/`, `location ~ \.php$` y `location /`. ¿Cuál atiende la petición `/static/x.php`?

- **A)** El que aparezca primero en el fichero, porque el orden es lo que decide.
- **B)** `location /`: es el prefijo más corto y actúa como respaldo de todo.
- **C)** `location ~ \.php$`: las expresiones regulares siempre ganan a los prefijos.
- **D)** `location ^~ /static/`: el prefijo prioritario impide mirar las regex.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** `location ^~ /static/`: el prefijo prioritario impide mirar las regex.

Orden: = exacta → ^~ prefijo prioritario → regex (la primera que case) → prefijo más largo.

*Fuente: Apuntes UT2 · apartado 5*

</details>

#### 11. Existen `location /img/` y `location ~* \.png$`. ¿Cuál atiende `/img/logo.png`?

- **A)** `location /img/`, porque el prefijo más largo que coincide es el que decide siempre.
- **B)** Los dos a la vez: Nginx combina las directivas de ambos bloques para esa petición.
- **C)** `location ~* \.png$`: sin `^~`, la regex se comprueba antes de usar el prefijo.
- **D)** Ninguno: Nginx devuelve un 500 por la ambigüedad entre un prefijo y una regex.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `location ~* \.png$`: sin `^~`, la regex se comprueba antes de usar el prefijo.

Sin `^~`, Nginx recuerda el prefijo más largo pero da preferencia a la primera regex que coincida.

*Fuente: Apuntes UT2 · apartado 5 · pregunta 4 de «Comprueba lo que sabes»*

</details>

#### 12. Con `location /docs/ { alias /srv/manual/; }`, ¿qué fichero busca Nginx para `/docs/a.pdf`? ¿Y con `root /srv/manual;`?

- **A)** Con alias, `/srv/manual/a.pdf`; con root, `/srv/manual/docs/a.pdf`.
- **B)** Los dos buscan `/srv/manual/a.pdf`, porque root y alias son sinónimos.
- **C)** Con alias, `/srv/manual/docs/a.pdf`; con root, `/srv/manual/a.pdf`.
- **D)** Los dos buscan `/srv/manual/docs/a.pdf`, porque añaden siempre la URL.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Con alias, `/srv/manual/a.pdf`; con root, `/srv/manual/docs/a.pdf`.

root añade la URL completa a la ruta; alias sustituye el prefijo del location.

*Fuente: Apuntes UT2 · apartado 5*

</details>

#### 13. En www.conf pones `root /home/alumno/dragos/sites/www;` y Nginx devuelve 404 a todo. ¿Por qué?

- **A)** root no admite rutas dentro de /home y para esos casos hay que usar alias.
- **B)** Falta reiniciar la VM para que Docker vea la carpeta nueva del proyecto.
- **C)** Es la ruta de la VM; Nginx solo ve rutas del contenedor, como `/var/www/www`.
- **D)** Falta dar permisos 777 a la carpeta para que el usuario nginx pueda leerla.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Es la ruta de la VM; Nginx solo ve rutas del contenedor, como `/var/www/www`.

Las rutas de root, alias, ssl_certificate o auth_basic_user_file son las del contenedor.

*Fuente: Apuntes UT2 · apartado 5*

</details>

#### 14. ¿Dónde debe ir `load_module modules/ngx_http_image_filter_module.so;`?

- **A)** Dentro del location que va a usar las directivas del módulo.
- **B)** En un fichero de conf.d, que es donde se configuran los módulos.
- **C)** Dentro del bloque http, justo antes del include de conf.d.
- **D)** Al principio de nginx.conf: solo se admite en el contexto main.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Al principio de nginx.conf: solo se admite en el contexto main.

load_module solo es válido en main; luego `image_filter` se usa en el location.

*Fuente: Apuntes UT2 · apartado 6*

</details>

#### 15. ¿Cómo compruebas qué módulos estáticos trae compilados la imagen de Nginx?

- **A)** `docker compose exec web nginx -V`, buscando las opciones `--with-…`.
- **B)** `docker image inspect nginx:1.30-alpine`, en la sección Modules.
- **C)** `docker compose exec web ls /etc/nginx/modules/`, que los lista todos.
- **D)** `docker compose exec web nginx -T`, que muestra los módulos activos.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** `docker compose exec web nginx -V`, buscando las opciones `--with-…`.

`ls /etc/nginx/modules/` muestra los dinámicos (.so); `nginx -V`, los compilados.

*Fuente: Apuntes UT2 · apartado 6*

</details>

#### 16. Necesitas el módulo brotli, que no viene en la imagen oficial. ¿Qué harías?

- **A)** Activarlo con `load_module`, porque todos los módulos vienen en la imagen.
- **B)** Instalarlo con `apk add` dentro del contenedor ya en marcha.
- **C)** Construir una imagen propia a partir de la oficial que lo añada.
- **D)** Activarlo con `a2enmod brotli` dentro del contenedor y recargar.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Construir una imagen propia a partir de la oficial que lo añada.

Nada se edita «a mano» dentro del contenedor; a2enmod es de Apache.

*Fuente: Apuntes UT2 · apartados 6 y 16*

</details>

#### 17. Con `gzip on;` configurado, haces `curl -sI http://www.dpl.test/css/estilos.css` sin cabeceras extra y la respuesta no trae `Content-Encoding: gzip`. ¿Qué pasa?

- **A)** gzip solo funciona sobre HTTPS y la petición se ha hecho por HTTP.
- **B)** El módulo gzip no está compilado en la imagen oficial y hay que cargarlo.
- **C)** Falta añadir text/html a gzip_types para que se comprima también el CSS.
- **D)** Es lo esperado: solo se comprime si el cliente envía `Accept-Encoding: gzip`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Es lo esperado: solo se comprime si el cliente envía `Accept-Encoding: gzip`.

Con `-H "Accept-Encoding: gzip"` sí llega comprimida.

*Fuente: Apuntes UT2 · apartado 6*

</details>

#### 18. Hay dos sitios en el puerto 80: www.conf con `listen 80 default_server;` e intranet.conf con `listen 80;`. Desde el anfitrión haces `curl -H "Host: otro.cualquiera" http://192.168.56.10/`. ¿Qué responde?

- **A)** La intranet, por ser el último bloque que se definió.
- **B)** La web pública (www), por ser el default_server.
- **C)** Un 400 Bad Request, porque ese Host no existe en el DNS.
- **D)** Un 404, porque ningún server_name coincide con ese Host.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La web pública (www), por ser el default_server.

Si ningún server_name coincide, responde el default_server o, si no hay, el primero definido.

*Fuente: Apuntes UT2 · apartados 7 y 8*

</details>

#### 19. ¿En qué orden compara Nginx la cabecera Host con los server_name?

- **A)** Orden alfabético de los ficheros de conf.d → nombre exacto → comodines.
- **B)** Expresiones regulares → nombre exacto → comodín final → comodín inicial.
- **C)** Nombre exacto → comodín inicial → comodín final → expresiones regulares.
- **D)** Comodín inicial → nombre exacto → expresiones regulares → comodín final.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Nombre exacto → comodín inicial → comodín final → expresiones regulares.

Antes, Nginx filtra por IP y puerto de la petición.

*Fuente: Apuntes UT2 · apartado 7*

</details>

#### 20. Quieres un segundo sitio en el puerto 8080 de la misma VM, con Nginx en Docker. ¿Qué hace falta además del `listen 8080;`?

- **A)** Nada más: Docker publica cualquier puerto en el que escuche Nginx dentro del contenedor.
- **B)** Publicar el puerto en compose.yaml (`"8080:8080"`) y hacer `docker compose up -d`.
- **C)** Abrir el 8080 con ufw, porque Docker respeta las reglas del cortafuegos de la VM.
- **D)** Añadir una segunda IP, 192.168.56.11, a la VM y al fichero /etc/hosts del anfitrión.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Publicar el puerto en compose.yaml (`"8080:8080"`) y hacer `docker compose up -d`.

Por IP o por puerto, en Docker hay que publicarlo en compose.yaml.

*Fuente: Apuntes UT2 · apartado 7*

</details>

#### 21. Quieres que `dpl.test` lleve siempre a `www.dpl.test` conservando la ruta pedida. ¿Qué línea usas en el server de dpl.test?

- **A)** `return 302 http://www.dpl.test/index.html;`
- **B)** `rewrite ^ http://www.dpl.test permanent;` sin ruta
- **C)** `return 301 http://www.dpl.test$request_uri;`
- **D)** `proxy_pass http://www.dpl.test$request_uri;`

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `return 301 http://www.dpl.test$request_uri;`

301 = redirección permanente; `$request_uri` conserva la ruta.

*Fuente: Apuntes UT2 · apartado 8*

</details>

#### 22. La intranet tiene `allow 192.168.56.0/24; deny all;`. Desde el anfitrión entras, pero con `curl` desde la propia VM recibes 403. ¿Por qué?

- **A)** La VM habla con Docker por IPv6 y la regla allow solo cubre direcciones IPv4 de la red.
- **B)** El anfitrión envía la contraseña de forma automática y la propia VM no la envía nunca.
- **C)** Desde la VM, Nginx ve la puerta de enlace de Docker (172.18.0.1), que no está permitida.
- **D)** Docker bloquea siempre las peticiones que salen de una máquina y vuelven a ella misma.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Desde la VM, Nginx ve la puerta de enlace de Docker (172.18.0.1), que no está permitida.

Compruébalo con `tail -1 logs/intranet.access.log` y prueba el acceso desde el anfitrión.

*Fuente: Apuntes UT2 · apartado 9*

</details>

#### 23. Alguien escribe `deny all;` y debajo `allow 192.168.56.0/24;`. ¿Quién entra?

- **A)** Solo la red 192.168.56.0/24, porque allow es más concreto que deny all.
- **B)** Nginx no arranca, porque allow tiene que ir siempre antes que deny.
- **C)** Todos, porque la última regla del bloque anula a las anteriores.
- **D)** Nadie: se aplica la primera regla que coincide, y deny all coincide con todos.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Nadie: se aplica la primera regla que coincide, y deny all coincide con todos.

El módulo access evalúa en orden y se queda con la primera coincidencia.

*Fuente: Apuntes UT2 · apartado 9*

</details>

#### 24. En un `curl -v` ves `Authorization: Basic YW5hOkxhbnphcm90ZTIwMjY=`. ¿Qué afirmación es correcta?

- **A)** Es `usuario:contraseña` en Base64, sin cifrar: se descodifica con `base64 -d`.
- **B)** Está cifrado con la clave pública del servidor y solo Nginx lo puede leer.
- **C)** Es el hash de la contraseña, el mismo resumen que guarda el fichero .htpasswd.
- **D)** Es un token de sesión aleatorio que Nginx generó y que caduca en minutos.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Es `usuario:contraseña` en Base64, sin cifrar: se descodifica con `base64 -d`.

Por eso la autenticación básica solo se usa con HTTPS.

*Fuente: Apuntes UT2 · apartado 10*

</details>

#### 25. Una petición a la intranet llega desde una IP permitida, pero sin usuario ni contraseña. La configuración tiene `satisfy all;`. ¿Qué responde Nginx?

- **A)** 200 OK, porque la IP permitida basta.
- **B)** 407 Proxy Authentication Required.
- **C)** 403 Forbidden, por una regla de acceso.
- **D)** 401 Unauthorized, con WWW-Authenticate.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 401 Unauthorized, con WWW-Authenticate.

401 = «no sé quién eres»; 403 = «sé quién eres o de dónde vienes y no puedes pasar».

*Fuente: Apuntes UT2 · apartado 10*

</details>

#### 26. ¿Por qué el `.htpasswd` se deja con `chown root:101` y permisos 640?

- **A)** 101 es el grupo del usuario nginx del contenedor: solo él (y root) lo leen.
- **B)** Docker exige que todos los ficheros montados pertenezcan al grupo 101.
- **C)** El UID 101 es el del alumno en la VM y así puede editarlo sin usar sudo.
- **D)** Con permisos 640 el fichero queda cifrado en el disco de la VM.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 101 es el grupo del usuario nginx del contenedor: solo él (y root) lo leen.

640 = lectura y escritura para root, lectura para el grupo 101, nada para otros.

*Fuente: Apuntes UT2 · apartado 10*

</details>

#### 27. ¿Para qué sirve el `-b` en `htpasswd -nb ana 'Lanzarote2026'` y qué riesgo tiene fuera del laboratorio?

- **A)** Crea el fichero si no existe; borra los usuarios que hubiera antes.
- **B)** Cifra la contraseña con bcrypt; no tiene riesgos y es la opción recomendada.
- **C)** Toma la contraseña de la orden; queda guardada en el historial del terminal.
- **D)** Añade el usuario al final del fichero; puede dejar usuarios duplicados.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Toma la contraseña de la orden; queda guardada en el historial del terminal.

En un servidor real: `htpasswd -n ana`, que la pide sin mostrarla.

*Fuente: Apuntes UT2 · apartado 10*

</details>

#### 28. Con `limit_req_zone … rate=5r/m;` y `limit_req zone=login burst=3;` en `/login`, sin ninguna línea `limit_req_status`, un robot lanza muchas peticiones seguidas. ¿Qué reciben las que exceden el límite?

- **A)** 401
- **B)** 429
- **C)** 403
- **D)** 503

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 503

Sin limit_req_status, el exceso se responde con 503. Con `limit_req_status 429;` (P2.2), con 429 Too Many Requests.

*Fuente: Apuntes UT2 · apartado 10 (ampliación) · P2.2 Teoría · apartado 10*

</details>

#### 29. Al crear el certificado del servidor, ¿por qué se añade `subjectAltName=DNS:dpl.test,DNS:*.dpl.test`?

- **A)** Porque el SAN guarda una clave privada distinta para cada subdominio de dpl.test.
- **B)** Porque el CN no admite dominios .test y hay que escribirlos en un campo distinto del certificado.
- **C)** Porque sin SAN el certificado caduca a los 30 días aunque la CA lo firme por un año.
- **D)** El navegador comprueba el nombre en el SAN, no en el CN; y el comodín cubre www, intranet y app.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El navegador comprueba el nombre en el SAN, no en el CN; y el comodín cubre www, intranet y app.

Con `*.dpl.test` un único certificado vale para los tres sitios.

*Fuente: Apuntes UT2 · apartado 11*

</details>

#### 30. `openssl x509 -in dpl.test.crt -noout -subject -issuer` muestra `subject=CN=www.dpl.test` e `issuer=CN=Dragos Studio CA`. ¿Qué es?

- **A)** Un certificado de servidor firmado por la CA propia del laboratorio.
- **B)** Un certificado autofirmado, porque lo generó el mismo servidor.
- **C)** Un certificado de Let's Encrypt emitido para www.dpl.test.
- **D)** Una CA intermedia que puede firmar otros certificados.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Un certificado de servidor firmado por la CA propia del laboratorio.

Autofirmado sería subject = issuer.

*Fuente: Apuntes UT2 · apartado 11*

</details>

#### 31. Al montar una CA propia, ¿por qué `ca.key` se guarda fuera del proyecto, en `~/pki`, y no en la carpeta `certs/` que se monta en Nginx?

- **A)** Porque update-ca-certificates solo lee las claves de las CA desde la carpeta ~/pki.
- **B)** Porque Nginx falla al arrancar si encuentra dos claves privadas en la misma carpeta.
- **C)** Porque certs/ se sube a Git y la clave de la CA tiene que ser pública para todos.
- **D)** Quien tenga la clave de la CA puede emitir certificados en los que confiarán tus equipos.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Quien tenga la clave de la CA puede emitir certificados en los que confiarán tus equipos.

Al proyecto solo llegan el certificado del servidor y su clave.

*Fuente: Apuntes UT2 · apartado 11*

</details>

#### 32. Tras `sudo update-ca-certificates` en el anfitrión, curl confía en tu CA, pero Firefox sigue mostrando el aviso. ¿Por qué?

- **A)** Firefox exige que el certificado esté firmado por Let's Encrypt o por otra CA pública.
- **B)** Firefox no admite certificados con comodín en el SAN y siempre muestra el aviso.
- **C)** Firefox usa su propio almacén de certificados; hay que importar la CA en sus ajustes.
- **D)** Hay que reiniciar el contenedor web para que Firefox detecte la nueva CA instalada.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Firefox usa su propio almacén de certificados; hay que importar la CA en sus ajustes.

Ajustes ▸ Privacidad y seguridad ▸ Certificados ▸ Autoridades ▸ Importar.

*Fuente: Apuntes UT2 · apartado 11*

</details>

#### 33. ¿Por qué la clave privada del servidor se monta al ejecutar el contenedor y no se copia dentro de la imagen?

- **A)** Cualquiera que descargue la imagen tendría la clave privada.
- **B)** Porque montada, la clave se renueva sola en cada arranque.
- **C)** Porque las imágenes no admiten ficheros de menos de 1 KB.
- **D)** Porque Nginx no puede leer ficheros que se copiaron con COPY.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Cualquiera que descargue la imagen tendría la clave privada.

Las .key no se envían, no se suben a Git y no entran en una imagen; permisos 600.

*Fuente: Apuntes UT2 · apartados 11 y 16*

</details>

#### 34. En el reto HTTP-01 con dos contenedores, ¿quién escribe el token y quién se lo sirve a Let's Encrypt?

- **A)** certbot sirve el token directamente en el puerto 80 de la VM, sin pasar por Nginx.
- **B)** Let's Encrypt escribe el token en el servidor por SSH y Nginx lo lee desde /etc/letsencrypt.
- **C)** certbot deja el token en ./certbot/www y Nginx lo sirve por el 80 en /.well-known/acme-challenge/.
- **D)** Nginx genera el token en ./certbot/www y certbot lo publica en el puerto 443 con TLS.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** certbot deja el token en ./certbot/www y Nginx lo sirve por el 80 en /.well-known/acme-challenge/.

Los dos contenedores comparten la carpeta ./certbot/www.

*Fuente: Apuntes UT2 · apartado 12*

</details>

#### 35. Los sitios del laboratorio usan dominios como `www.dpl.test`. ¿Por qué no se puede pedir para ellos un certificado a Let's Encrypt?

- **A)** Porque Let's Encrypt cobra por los certificados con comodín, como *.dpl.test.
- **B)** Necesita llegar al servidor desde Internet con un dominio real, y .test no existe.
- **C)** Porque Let's Encrypt no emite certificados para servidores que tienen HTTP/2 activado.
- **D)** Porque certbot no se puede ejecutar dentro de un contenedor de Docker en una VM.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Necesita llegar al servidor desde Internet con un dominio real, y .test no existe.

`.test` está reservado para pruebas (RFC 2606).

*Fuente: Apuntes UT2 · apartados 0 y 12*

</details>

#### 36. ¿Qué fichero de Let's Encrypt debe usar Nginx en `ssl_certificate`?

- **A)** `chain.pem` (solo la CA intermedia)
- **B)** `privkey.pem` (la clave privada del sitio)
- **C)** `fullchain.pem` (certificado + intermedia)
- **D)** `cert.pem` (solo el certificado del sitio)

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `fullchain.pem` (certificado + intermedia)

privkey.pem va en ssl_certificate_key.

*Fuente: Apuntes UT2 · apartado 12*

</details>

#### 37. La línea de crontab `30 3 * * 1 … certbot renew -q && … nginx -s reload` se ejecuta…

- **A)** todos los días a las 3:30 y a la 1:00.
- **B)** cada 30 minutos entre las 3:00 y las 4:00.
- **C)** el día 1 de cada mes a las 3:30.
- **D)** los lunes a las 3:30.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** los lunes a las 3:30.

Campos: minuto hora día-del-mes mes día-de-la-semana (1 = lunes).

*Fuente: Apuntes UT2 · apartado 12*

</details>

#### 38. La cabecera `Strict-Transport-Security "max-age=63072000"`, ¿durante cuánto tiempo obliga al navegador a usar HTTPS?

- **A)** 2 días
- **B)** 63 días
- **C)** 2 años
- **D)** 2 meses

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 2 años

63 072 000 s ÷ 86 400 = 730 días. Mientras dure, no entrará por HTTP aunque quites la cabecera.

*Fuente: Apuntes UT2 · apartado 13*

</details>

#### 39. ¿Por qué conviene empezar HSTS con `max-age=300`?

- **A)** Porque con valores altos Nginx consume más memoria en la caché de sesiones TLS.
- **B)** Porque los navegadores rechazan más de 300 segundos la primera vez que la reciben.
- **C)** Porque Let's Encrypt solo admite valores cortos en los certificados recién emitidos.
- **D)** Porque el navegador recuerda HSTS durante max-age aunque quites la cabecera.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Porque el navegador recuerda HSTS durante max-age aunque quites la cabecera.

Primero valores cortos, y solo cuando estés seguro, valores largos.

*Fuente: Apuntes UT2 · apartado 13*

</details>

#### 40. Con el snippet TLS de los apuntes, ¿qué versiones de TLS acepta el servidor?

- **A)** TLS 1.0, 1.1, 1.2 y 1.3.
- **B)** Solo TLS 1.2 y TLS 1.3.
- **C)** Solo TLS 1.3, la versión actual.
- **D)** SSLv3 y todas las de TLS.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Solo TLS 1.2 y TLS 1.3.

`ssl_protocols TLSv1.2 TLSv1.3;` deja fuera SSLv3, TLS 1.0 y 1.1. Se comprueba con nmap ssl-enum-ciphers o testssl.sh.

*Fuente: Apuntes UT2 · apartado 13*

</details>

#### 41. En la salida de `curl -sv https://www.dpl.test/` aparece `ALPN: server accepted h2`. ¿Qué significa?

- **A)** El certificado tiene dos nombres en el SAN.
- **B)** La conexión usa HTTP/2, activado con `http2 on;`.
- **C)** El navegador ha aceptado la cabecera HSTS.
- **D)** El servidor usa TLS 1.2 en lugar de TLS 1.3.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La conexión usa HTTP/2, activado con `http2 on;`.

ALPN negocia el protocolo de aplicación dentro del saludo TLS.

*Fuente: Apuntes UT2 · apartado 13*

</details>

#### 42. Añades `add_header Cache-Control "no-store";` dentro de un location y, de repente, `curl -I` ya no muestra las cabeceras de seguridad. ¿Por qué?

- **A)** Porque la cabecera Cache-Control: no-store desactiva el resto de cabeceras de la respuesta.
- **B)** Si un location define algún add_header, deja de heredar todos los del server.
- **C)** Porque add_header solo admite una cabecera por bloque y la nueva sustituye al snippet.
- **D)** Porque falta el parámetro always en la nueva add_header y Nginx descarta las demás.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Si un location define algún add_header, deja de heredar todos los del server.

Es «la trampa de add_header».

*Fuente: Apuntes UT2 · apartado 14*

</details>

#### 43. ¿Qué cabecera evita que otra web cargue la tuya dentro de un marco para engañar al usuario (clickjacking)?

- **A)** X-Frame-Options: SAMEORIGIN
- **B)** Permissions-Policy: camera=()
- **C)** X-Content-Type-Options: nosniff
- **D)** Referrer-Policy: strict-origin-when-cross-origin

<details><summary>Ver respuesta</summary>

**Respuesta: A)** X-Frame-Options: SAMEORIGIN

nosniff evita que el navegador adivine el tipo de fichero; CSP frena el XSS.

*Fuente: Apuntes UT2 · apartado 14*

</details>

#### 44. ¿Para qué sirve `location ~ /\. { deny all; }` en el snippet de seguridad?

- **A)** Para no servir nunca ficheros ocultos como .git, .env o .htpasswd.
- **B)** Para bloquear todas las peticiones a la raíz de cada sitio.
- **C)** Para que no se listen las carpetas que no tienen index.html.
- **D)** Para que no se pueda pedir ninguna URL que termine en un punto.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Para no servir nunca ficheros ocultos como .git, .env o .htpasswd.

El listado de carpetas lo controla autoindex (off por defecto).

*Fuente: Apuntes UT2 · apartado 14*

</details>

#### 45. En una SPA, al recargar el navegador en `/productos/7` aparece un 404. ¿Qué ajuste lo resuelve?

- **A)** `try_files $uri $uri/ /index.html;`
- **B)** `error_page 404 =200 /productos/;`
- **C)** `proxy_pass http://app:3000/index.html;`
- **D)** `client_max_body_size 20m;`

<details><summary>Ver respuesta</summary>

**Respuesta: A)** `try_files $uri $uri/ /index.html;`

Esa ruta no existe en disco: la resuelve el JavaScript del navegador.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 46. Pides `index.php` y el navegador lo descarga en lugar de ejecutarlo. ¿Qué falta?

- **A)** Publicar el puerto 9000 del contenedor php en el compose.yaml del proyecto.
- **B)** Instalar PHP dentro del contenedor de Nginx con un Dockerfile propio.
- **C)** Un `location ~ \.php$` que lo pase a PHP-FPM con `fastcgi_pass php:9000`.
- **D)** Añadir `index.php` a la directiva index del server para que se ejecute.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Un `location ~ \.php$` que lo pase a PHP-FPM con `fastcgi_pass php:9000`.

Sin ese location, Nginx lo sirve como un fichero estático más.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 47. PHP-FPM responde «File not found.» al pedir un .php que sí existe en `./sites/php`. ¿Causa típica?

- **A)** El fichero .php tiene permisos 644 y PHP-FPM necesita permisos 777 para ejecutarlo.
- **B)** Falta `http2 on;` en el server, y PHP-FPM no acepta peticiones por HTTP/1.1.
- **C)** El contenedor php no publica el puerto 9000 hacia el anfitrión en compose.yaml.
- **D)** La carpeta no está montada en la misma ruta en web y en php, o falta SCRIPT_FILENAME.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** La carpeta no está montada en la misma ruta en web y en php, o falta SCRIPT_FILENAME.

Nginx le dice a PHP-FPM «ejecuta /var/www/php/index.php»: esa ruta debe existir en el contenedor php.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 48. Nginx (servicio `web`) y una aplicación Node.js (servicio `app`) están en el mismo compose.yaml. ¿Por qué el proxy usa `proxy_pass http://app:3000` y no `http://127.0.0.1:3000`?

- **A)** Porque 127.0.0.1 solo funciona con HTTPS y la aplicación escucha en HTTP plano.
- **B)** Porque Docker prohíbe usar direcciones de loopback en la directiva proxy_pass.
- **C)** Dentro del contenedor web, 127.0.0.1 es el propio web; la app está en otro contenedor.
- **D)** Porque así Nginx reparte la carga entre varias instancias del servicio app.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Dentro del contenedor web, 127.0.0.1 es el propio web; la app está en otro contenedor.

La red de Compose hace de DNS.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 49. El contenedor web queda en Restarting y `docker compose logs web` dice `host not found in upstream "app"`. ¿Qué revisas?

- **A)** El certificado no incluye «app» en el SAN y Nginx no puede validar el upstream.
- **B)** El servicio app no existe o está mal escrito en compose.yaml (o falta en depends_on).
- **C)** Los permisos de ./logs impiden a Nginx escribir y por eso no resuelve el upstream.
- **D)** El puerto 3000 está cerrado en ufw y Docker no puede llegar al contenedor app.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** El servicio app no existe o está mal escrito en compose.yaml (o falta en depends_on).

Nginx comprueba al arrancar que puede resolver los upstream.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 50. Una aplicación detrás de Nginx con HTTPS genera enlaces que empiezan por `http://`. ¿Qué falta?

- **A)** `proxy_set_header Host $host;`
- **B)** `proxy_set_header X-Forwarded-Proto $scheme;`
- **C)** `proxy_set_header X-Real-IP $remote_addr;`
- **D)** `proxy_read_timeout 60s;`

<details><summary>Ver respuesta</summary>

**Respuesta: B)** `proxy_set_header X-Forwarded-Proto $scheme;`

La app no sabe que el cliente usó HTTPS.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 51. El chat en tiempo real de la aplicación no conecta a través de Nginx. ¿Qué cabeceras faltan?

- **A)** X-Real-IP y X-Forwarded-For, con proxy_set_header.
- **B)** Strict-Transport-Security y X-Frame-Options, con always.
- **C)** Upgrade y Connection, con proxy_http_version 1.1.
- **D)** Accept-Encoding y Content-Encoding, con gzip_vary on.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Upgrade y Connection, con proxy_http_version 1.1.

Son las necesarias para WebSockets.

*Fuente: Apuntes UT2 · apartado 15*

</details>

#### 52. ¿Qué ventaja tiene una imagen de varias etapas para una SPA?

- **A)** Hace que la SPA se compile de nuevo cada vez que arranca el contenedor de Nginx.
- **B)** La imagen final solo lleva Nginx y los ficheros generados, sin Node ni código fuente.
- **C)** Guarda los certificados en una etapa separada y cifrada que no se publica nunca.
- **D)** Permite ejecutar Node y Nginx a la vez dentro del mismo contenedor en producción.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La imagen final solo lleva Nginx y los ficheros generados, sin Node ni código fuente.

Imagen más pequeña y con menos superficie de ataque.

*Fuente: Apuntes UT2 · apartado 16*

</details>

#### 53. ¿Para qué sirven los ficheros de `/etc/nginx/templates/*.template` en la imagen oficial?

- **A)** Son páginas de error que Nginx muestra cuando falla un upstream, una por cada código 5xx.
- **B)** Al arrancar se sustituyen variables de entorno, y una misma imagen sirve en pruebas y producción.
- **C)** Contienen certificados de prueba que la imagen oficial usa mientras no montes los tuyos.
- **D)** Son configuraciones de ejemplo que la imagen copia a conf.d solo la primera vez que arranca.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Al arrancar se sustituyen variables de entorno, y una misma imagen sirve en pruebas y producción.

DOMINIO se define en environment de compose.yaml.

*Fuente: Apuntes UT2 · apartado 16*

</details>

#### 54. En una VM de la nube cierras el puerto 3001 con ufw, pero Grafana, publicado con `"3001:3000"`, sigue accesible desde Internet. ¿Por qué?

- **A)** Los puertos que publica Docker se saltan ufw: hay que publicarlo en 127.0.0.1 o no publicarlo.
- **B)** ufw necesita reiniciar la VM para aplicar las reglas nuevas a los puertos que ya estaban abiertos.
- **C)** Grafana abre su propio túnel cifrado, que atraviesa cualquier cortafuegos instalado en el sistema.
- **D)** El grupo de seguridad de la nube tiene prioridad sobre ufw y vuelve a abrir el puerto 3001.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Los puertos que publica Docker se saltan ufw: hay que publicarlo en 127.0.0.1 o no publicarlo.

Por ejemplo: `"127.0.0.1:3001:3000"`.

*Fuente: Apuntes UT2 · apartado 17*

</details>

#### 55. El TLS termina en un balanceador gestionado de la nube. ¿Qué IP ve Nginx como origen y qué hay que hacer?

- **A)** La de la puerta de enlace de Docker, igual que cuando pruebas desde la propia VM.
- **B)** Ninguna: el balanceador oculta la IP de origen y no hay forma de recuperarla.
- **C)** La del balanceador; hay que fiarse de X-Forwarded-For y X-Forwarded-Proto (realip).
- **D)** La del cliente, porque el balanceador la conserva siempre al reenviar la petición.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La del balanceador; hay que fiarse de X-Forwarded-For y X-Forwarded-Proto (realip).

Si no, fallan los logs, las reglas allow/deny y las redirecciones.

*Fuente: Apuntes UT2 · apartado 17*

</details>

#### 56. En la imagen oficial, sin montar `./logs`, ¿dónde quedan los logs de Nginx?

- **A)** En /var/log/nginx del contenedor, y se borran cada vez que se apaga la VM.
- **B)** Son enlaces a la salida estándar; se ven con `docker compose logs -f web`.
- **C)** En /var/lib/docker/nginx/ de la VM, en un fichero distinto por cada sitio.
- **D)** En ningún sitio: la imagen oficial trae los logs desactivados por defecto.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Son enlaces a la salida estándar; se ven con `docker compose logs -f web`.

Al montar ./logs ocultamos esos enlaces y los logs pasan a ser ficheros en la VM.

*Fuente: Apuntes UT2 · apartado 18*

</details>

#### 57. Una línea de log con el formato «dpl» termina en `rt=2.410 urt=2.402`. ¿Dónde está la lentitud?

- **A)** En el disco de la VM, porque el log tarda en escribirse en ./logs.
- **B)** En la red o en el cliente, porque rt es algo mayor que urt en esa petición.
- **C)** En Nginx, que tarda 2,4 s en procesar la configuración de cada petición.
- **D)** En la aplicación: casi todo el tiempo total es tiempo de respuesta del upstream.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** En la aplicación: casi todo el tiempo total es tiempo de respuesta del upstream.

Si rt y urt son altos, la lenta es la app; si solo rt es alto, la red o el cliente.

*Fuente: Apuntes UT2 · apartado 18*

</details>

#### 58. ¿Qué muestra `awk '{print $9}' www.access.log | sort | uniq -c | sort -rn`?

- **A)** Las rutas más pedidas, ordenadas de más a menos.
- **B)** Cuántas peticiones hay de cada código de estado.
- **C)** Los bytes enviados en cada una de las peticiones.
- **D)** Las 9 direcciones IP más activas del sitio.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Cuántas peticiones hay de cada código de estado.

En el formato combined, el campo 9 es el código de estado; el 1, la IP.

*Fuente: Apuntes UT2 · apartado 18*

</details>

#### 59. En la configuración de logrotate, ¿para qué sirve `docker compose exec -T web nginx -s reopen` en postrotate?

- **A)** Para que Nginx abra ficheros de log nuevos tras la rotación.
- **B)** Para comprimir los logs rotados dentro del contenedor.
- **C)** Para reiniciar el contenedor y liberar memoria.
- **D)** Para recargar la configuración por si cambió por la noche.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Para que Nginx abra ficheros de log nuevos tras la rotación.

Sin reopen, Nginx seguiría escribiendo en el fichero ya rotado.

*Fuente: Apuntes UT2 · apartado 18*

</details>

#### 60. ¿Dónde debe quedar el informe HTML que genera GoAccess y por qué?

- **A)** En un sitio protegido, como la intranet: revela IP, rutas internas y errores.
- **B)** En la web pública, para que los clientes puedan consultar las estadísticas.
- **C)** En la carpeta certs/, que no se sube a Git por contener datos sensibles.
- **D)** Dentro de la imagen propia, para que no se pierda al recrear el contenedor.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** En un sitio protegido, como la intranet: revela IP, rutas internas y errores.

Los informes de logs también son datos sensibles.

*Fuente: Apuntes UT2 · apartado 19*

</details>

#### 61. En la plataforma de logs de la unidad, ¿qué hace cada pieza?

- **A)** Alloy almacena los logs; Grafana lee los ficheros; Loki dibuja los paneles en directo.
- **B)** Alloy lee y envía; Loki almacena y consulta con LogQL; Grafana muestra paneles y alertas.
- **C)** Loki lee los ficheros; Alloy los almacena y consulta; Grafana genera informes en HTML.
- **D)** Grafana lee los ficheros; Loki muestra los paneles; Alloy envía las alertas por correo.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Alloy lee y envía; Loki almacena y consulta con LogQL; Grafana muestra paneles y alertas.

La alternativa más conocida es Elastic Stack: Filebeat → Elasticsearch → Kibana. Promtail se dio por finalizado en 2026.

*Fuente: Apuntes UT2 · apartado 20*

</details>

#### 62. ¿Qué consulta LogQL muestra solo las líneas con 404?

- **A)** `SELECT * FROM nginx WHERE status = 404`
- **B)** `{job="nginx"} |= " 404 "`
- **C)** `{job="nginx", status="404"}`
- **D)** `grep " 404 " {job="nginx"}`

<details><summary>Ver respuesta</summary>

**Respuesta: B)** `{job="nginx"} |= " 404 "`

`|=` filtra las líneas que contienen el texto.

*Fuente: Apuntes UT2 · apartado 20*

</details>

#### 63. Con Docker, ¿qué hace falta para reconstruir el servidor en otra máquina?

- **A)** `git clone`, crear lo que no está en Git (certs/, nginx/auth/…) y `docker compose up -d`.
- **B)** Copiar el contenedor en marcha con `docker commit` y llevar la imagen resultante en un USB.
- **C)** Exportar la VM completa, porque la configuración vive dentro del contenedor en marcha.
- **D)** Reinstalar Nginx con apt en la máquina nueva y copiar /etc/nginx desde la VM antigua.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** `git clone`, crear lo que no está en Git (certs/, nginx/auth/…) y `docker compose up -d`.

Es la idea de infraestructura como código.

*Fuente: Apuntes UT2 · apartado 21*

</details>

#### 64. ¿Qué carpeta del proyecto NO va en el `.gitignore` según los apuntes?

- **A)** `certs/`
- **B)** `nginx/conf.d/`
- **C)** `logs/`
- **D)** `nginx/auth/`

<details><summary>Ver respuesta</summary>

**Respuesta: B)** `nginx/conf.d/`

Al .gitignore van certs/ (claves), nginx/auth/ (contraseñas), certbot/ y logs/ (IP).

*Fuente: Apuntes UT2 · apartado 21*

</details>

#### 65. ¿Cuál de estas medidas NO forma parte del checklist de un servidor web seguro?

- **A)** Montar la configuración en solo lectura (`:ro`), salvo la carpeta de logs.
- **B)** Que solo el servicio web publique puertos; app, php y db, en la red interna.
- **C)** Guardar las contraseñas en hash, con permisos 640 y grupo 101 (nginx).
- **D)** Usar la etiqueta `latest` para tener siempre la última versión de Nginx.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Usar la etiqueta `latest` para tener siempre la última versión de Nginx.

El checklist pide la imagen con versión fijada (`nginx:1.30-alpine`), nunca latest.

*Fuente: Apuntes UT2 · apartado 23*

</details>

---

## P2.1 · Teoría · Nginx y PHP en Docker

#### 66. ¿Por qué un contenedor arranca en segundos y una máquina virtual en minutos?

- **A)** El contenedor guarda en memoria una copia del sistema ya arrancado; la VM lo carga del disco.
- **B)** El contenedor usa un hipervisor de tipo 1, mucho más rápido que el de tipo 2 de la VM.
- **C)** El contenedor es un proceso que comparte el kernel del anfitrión; la VM arranca un SO completo.
- **D)** El contenedor no prepara red ni disco hasta la primera petición; la VM los prepara al arrancar.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** El contenedor es un proceso que comparte el kernel del anfitrión; la VM arranca un SO completo.

Por eso ocupa megas en lugar de gigas. A cambio, aísla menos que una VM.

*Fuente: P2.1 Teoría · apartado 1*

</details>

#### 67. ¿Qué inconveniente tiene usar `nginx` a secas (o `nginx:latest`) en el compose.yaml del proyecto?

- **A)** Docker no permite arrancar imágenes sin etiqueta y `up -d` da un error.
- **B)** Un día cualquiera puede descargar otra versión y el proyecto dejar de funcionar.
- **C)** `latest` es una imagen de pruebas sin los módulos de HTTPS ni de compresión.
- **D)** `latest` está basada en Debian y no admite montajes de solo lectura.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Un día cualquiera puede descargar otra versión y el proyecto dejar de funcionar.

Regla de oro: fija la versión, por ejemplo `nginx:1.30-alpine`.

*Fuente: P2.1 Teoría · apartado 2*

</details>

#### 68. En `nginx:1.30-alpine`, ¿qué es cada parte?

- **A)** `nginx`, la etiqueta; `1.30-alpine`, el repositorio de Docker Hub.
- **B)** `nginx`, el repositorio; `1.30-alpine`, la etiqueta (Nginx 1.30 sobre Alpine).
- **C)** `nginx`, el contenedor; `1.30`, el puerto; `alpine`, el registro de origen.
- **D)** `nginx`, el registro; `1.30-alpine`, el nombre del contenedor que se creará.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** `nginx`, el repositorio; `1.30-alpine`, la etiqueta (Nginx 1.30 sobre Alpine).

Repositorio : etiqueta (tag).

*Fuente: P2.1 Teoría · apartado 2*

</details>

#### 69. Un contenedor está en estado **Exited**. ¿Qué afirmación es correcta?

- **A)** Admite `docker exec`, pero ya no muestra la salida con `docker logs`.
- **B)** Sigue en marcha, pero ha cerrado los puertos que tenía publicados.
- **C)** Se ha borrado del todo y hay que volver a crearlo con `docker run`.
- **D)** Está parado y conserva sus datos; `docker start` lo pone en marcha.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Está parado y conserva sus datos; `docker start` lo pone en marcha.

Estados: en marcha (Up) → parado (Exited) → borrado (rm). logs, exec y ps solo en marcha.

*Fuente: P2.1 Teoría · apartado 3*

</details>

#### 70. ¿Qué opción de `docker run` borra el contenedor automáticamente al pararse?

- **A)** -d
- **B)** -it
- **C)** --rm
- **D)** --name

<details><summary>Ver respuesta</summary>

**Respuesta: C)** --rm

Para contenedores de usar y tirar, como el `htpasswd` de la imagen httpd.

*Fuente: P2.1 Teoría · apartado 3*

</details>

#### 71. Cambias un fichero con `docker exec` dentro del contenedor web y después haces `docker compose down` y `up -d`. ¿Qué pasa con el cambio?

- **A)** Se conserva, porque Docker guarda los cambios en la imagen al hacer down.
- **B)** Se conserva, porque down solo para los contenedores sin borrarlos.
- **C)** Se pierde: vivía en la capa de escritura del contenedor recreado.
- **D)** Se pierde solo si estaba en una carpeta montada con `:ro`.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Se pierde: vivía en la capa de escritura del contenedor recreado.

Nada importante se guarda «a mano» dentro de un contenedor.

*Fuente: P2.1 Teoría · apartado 4*

</details>

#### 72. Lanzas tres Nginx a la vez con `-p 8081:80`, `-p 8082:80` y `-p 8083:80`. ¿Funciona?

- **A)** Sí, pero solo responde el primero; los otros dos quedan en espera.
- **B)** No: los tres intentan usar el mismo puerto 80 y chocan entre sí.
- **C)** No: un puerto de contenedor solo se puede publicar una vez por VM.
- **D)** Sí: cada uno usa su 80 interno y un puerto distinto en la VM.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Sí: cada uno usa su 80 interno y un puerto distinto en la VM.

Izquierda = fuera (la VM); derecha = dentro (el contenedor).

*Fuente: P2.1 Teoría · apartado 5*

</details>

#### 73. Montas tu carpeta `nginx/conf.d` vacía sobre `/etc/nginx/conf.d`. ¿Qué pasa con el `default.conf` que traía la imagen?

- **A)** Se mantiene, y tus ficheros se añaden junto a él dentro de conf.d.
- **B)** Desaparece: el montaje tapa lo que la imagen tenía en esa ruta.
- **C)** Se mueve a /etc/nginx/conf.d.bak dentro del contenedor web.
- **D)** Se copia automáticamente a tu carpeta conf.d vacía de la VM.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Desaparece: el montaje tapa lo que la imagen tenía en esa ruta.

Es una de las dos trampas típicas de los montajes.

*Fuente: P2.1 Teoría · apartado 6*

</details>

#### 74. ¿Qué tipo de montaje es más adecuado para los datos de una base de datos, según la teoría?

- **A)** Ninguno: los datos se guardan dentro de la propia imagen.
- **B)** Un bind mount de solo lectura, como `./datos:/var/lib/mysql:ro`.
- **C)** Un montaje de la carpeta /tmp de la VM, que se limpia sola.
- **D)** Un volumen con nombre, como `datos:/var/lib/mysql`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Un volumen con nombre, como `datos:/var/lib/mysql`.

Bind mount para lo que editas tú; volumen con nombre para datos que gestiona Docker.

*Fuente: P2.1 Teoría · apartado 6*

</details>

#### 75. ¿Qué orden valida la sintaxis de compose.yaml antes de arrancar?

- **A)** docker compose exec web nginx -t
- **B)** docker compose config
- **C)** docker compose ps
- **D)** docker compose up --dry-run

<details><summary>Ver respuesta</summary>

**Respuesta: B)** docker compose config

Si no hay salida de error, la sintaxis es correcta.

*Fuente: P2.1 Teoría · apartado 7*

</details>

#### 76. ¿Qué problema tiene este fragmento?

```yaml
services:
  web:
    image: nginx:1.30-alpine
   ports:
      - "80:80"
```

- **A)** `ports` tiene 3 espacios de sangría y no queda dentro de `web`.
- **B)** La imagen `nginx:1.30-alpine` debe ir entre comillas dobles.
- **C)** Falta la versión del formato al principio del fichero.
- **D)** La lista de puertos tiene que ir en una línea entre corchetes.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** `ports` tiene 3 espacios de sangría y no queda dentro de `web`.

La sangría marca la jerarquía: siempre espacios, dos por nivel.

*Fuente: P2.1 Teoría · apartado 7*

</details>

#### 77. ¿Qué hace `docker compose down`?

- **A)** Para y borra contenedores, red y carpetas montadas del proyecto.
- **B)** Para los contenedores sin borrarlos, igual que `docker compose stop`.
- **C)** Borra las imágenes descargadas del proyecto para liberar espacio.
- **D)** Para y borra contenedores y red; las carpetas montadas no se tocan.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Para y borra contenedores y red; las carpetas montadas no se tocan.

Mito: «docker compose down borra mis ficheros».

*Fuente: P2.1 Teoría · apartados 8 y 14*

</details>

#### 78. En la carpeta `p21-ana`, el servicio `web` crea un contenedor. ¿Cómo se llama?

- **A)** ana-web
- **B)** p21-ana-web-1
- **C)** web
- **D)** p21-ana_web

<details><summary>Ver respuesta</summary>

**Respuesta: B)** p21-ana-web-1

Proyecto-servicio-número. Con `docker compose` usas el nombre del servicio (web).

*Fuente: P2.1 Teoría · apartado 8*

</details>

#### 79. Has cambiado, por este orden, compose.yaml, php.conf e index.html. ¿Qué aplica cada cambio?

- **A)** `nginx -s reload` en los tres casos.
- **B)** `restart web`, `up -d` y `nginx -s reload`.
- **C)** `up -d` en los tres casos.
- **D)** `up -d`, `nginx -s reload` y nada.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** `up -d`, `nginx -s reload` y nada.

Y si cambias la configuración de PHP: `restart php`.

*Fuente: P2.1 Teoría · apartado 8*

</details>

#### 80. ¿Por qué Nginx llega al servicio php aunque este no publique ningún puerto?

- **A)** Docker publica el 9000 en la VM automáticamente al usar depends_on.
- **B)** Nginx usa la IP 172.18.0.2, que siempre es la del segundo servicio.
- **C)** PHP-FPM escucha en 127.0.0.1:9000, que comparten todos los contenedores.
- **D)** Están en la red de Compose y Docker resuelve el nombre `php` como un DNS.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Están en la red de Compose y Docker resuelve el nombre `php` como un DNS.

Las IP internas pueden cambiar; el nombre no.

*Fuente: P2.1 Teoría · apartado 9*

</details>

#### 81. ¿Qué recibe PHP-FPM de Nginx en cada petición a un .php?

- **A)** El código del script, que Nginx lee del disco y le envía por FastCGI.
- **B)** La ruta del script (SCRIPT_FILENAME), que PHP-FPM abre en su contenedor.
- **C)** El HTML ya generado por Nginx, que PHP-FPM solo se encarga de comprimir.
- **D)** Una copia completa del fichero .php junto con sus permisos de lectura.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La ruta del script (SCRIPT_FILENAME), que PHP-FPM abre en su contenedor.

Por eso la web debe estar montada en la misma ruta en los dos contenedores.

*Fuente: P2.1 Teoría · apartado 12*

</details>

#### 82. En el bloque PHP, ¿para qué sirve `try_files $uri =404;`?

- **A)** Para responder 404 sin molestar a PHP si el fichero no existe.
- **B)** Para buscar index.php cuando la URL termina en barra.
- **C)** Para reenviar a PHP-FPM las peticiones de ficheros estáticos.
- **D)** Para servir el .php como texto si PHP-FPM no responde.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Para responder 404 sin molestar a PHP si el fichero no existe.

Es la línea ② del bloque explicado en la teoría.

*Fuente: P2.1 Teoría · apartado 12*

</details>

#### 83. ¿Por qué existe la imagen `php:8.4-apache` y no una equivalente con Nginx?

- **A)** Porque Nginx no puede servir páginas PHP de ninguna forma posible.
- **B)** Apache ejecuta PHP él mismo con mod_php; con Nginx siempre se separa.
- **C)** Porque PHP-FPM solo funciona detrás de un servidor Apache.
- **D)** Porque la licencia de Nginx prohíbe distribuirlo junto a PHP.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Apache ejecuta PHP él mismo con mod_php; con Nginx siempre se separa.

Con Nginx: un servidor web y un intérprete, cada uno en lo suyo.

*Fuente: P2.1 Teoría · apartado 11*

</details>

#### 84. Subes un fichero de 3 MB y recibes un 413. Lo arreglas y ahora la página carga, pero dice que el fichero llegó con error. ¿Qué ocurre?

- **A)** Has abierto el límite de Nginx, pero PHP sigue en upload_max_filesize = 2 MB.
- **B)** Nginx sigue cortando la petición, pero ahora devuelve 200 en lugar de 413.
- **C)** El navegador dividió el fichero en dos partes y PHP solo recibió la primera.
- **D)** PHP-FPM no puede escribir en la carpeta, porque está montada con `:ro`.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Has abierto el límite de Nginx, pero PHP sigue en upload_max_filesize = 2 MB.

Dos puertas, dos límites: Nginx 1 MB y PHP 2 MB (post_max_size 8 MB) por defecto.

*Fuente: P2.1 Teoría · apartado 13*

</details>

#### 85. ¿Dónde se configuran los límites de subida de PHP en el contenedor oficial y cómo se aplican?

- **A)** En compose.yaml, con environment: UPLOAD=10M, y basta con nginx -s reload.
- **B)** En un .ini montado en /usr/local/etc/php/conf.d/, y luego se reinicia php.
- **C)** En php.conf de Nginx, con fastcgi_param upload_max_filesize, y se recarga.
- **D)** En /etc/php.ini de la VM, que el contenedor php lee automáticamente.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** En un .ini montado en /usr/local/etc/php/conf.d/, y luego se reinicia php.

Se comprueba con `docker compose exec php php -i | grep upload_max`.

*Fuente: P2.1 Teoría · apartado 13*

</details>

---

## P2.1 · Enunciado · Mi primer servidor en contenedores

#### 86. Al ejecutar `docker run --rm hello-world` sale «permission denied … docker.sock». ¿Qué haces?

- **A)** Ejecutar `sudo systemctl disable --now nginx` y repetir.
- **B)** Reinstalar Docker con `sudo apt install docker.io` y reiniciar.
- **C)** `sudo usermod -aG docker $USER` y cerrar y abrir la sesión.
- **D)** Cambiar los permisos de /var/run/docker.sock a 777.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `sudo usermod -aG docker $USER` y cerrar y abrir la sesión.

Tu usuario no está en el grupo docker.

*Fuente: P2.1 Enunciado · apartados 2 y 10*

</details>

#### 87. Lanzas un Nginx con `docker run -d --name prueba -p 8080:80 nginx:1.30-alpine`, cambias su index.html con `docker exec`, lo borras y lo creas otra vez. Después lanzas otro con `-v ~/prueba-web:/usr/share/nginx/html:ro` y editas el index.html en la VM. ¿Qué observas?

- **A)** Los dos se conservan, porque Docker guarda la capa de escritura al borrar el contenedor.
- **B)** El del montaje no se ve, porque `:ro` impide que Nginx lea el fichero de la VM.
- **C)** Los dos cambios se pierden en cuanto se recrea el contenedor correspondiente.
- **D)** El cambio hecho con exec se pierde al recrear; el del montaje se ve al instante y se conserva.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El cambio hecho con exec se pierde al recrear; el del montaje se ve al instante y se conserva.

`:ro` impide que el contenedor modifique el montaje, no que lo lea.

*Fuente: P2.1 Enunciado · apartado 3*

</details>

#### 88. El proyecto está en `~/p21-ana` y compose.yaml monta `./sites:/var/www:ro` en el servicio web. ¿Por qué el sitio estático usa `root /var/www/estatico;` y no `root ~/p21-ana/sites/estatico;`?

- **A)** /var/www es la única carpeta con permisos de lectura en Alpine.
- **B)** La ruta de la VM solo funciona con alias, no con root.
- **C)** Nginx ve la ruta del contenedor: `./sites` está montada en `/var/www`.
- **D)** Nginx no admite el carácter ~ en ninguna de sus directivas.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Nginx ve la ruta del contenedor: `./sites` está montada en `/var/www`.

Es una de las preguntas de la validación de la Parte 1.

*Fuente: P2.1 Enunciado · apartado 4*

</details>

#### 89. El servicio web monta `./nginx/conf.d:/etc/nginx/conf.d:ro`, `./sites:/var/www:ro` y `./logs:/var/log/nginx`. ¿Por qué el último no lleva `:ro`?

- **A)** Configuración y webs solo se leen; en logs Nginx tiene que escribir.
- **B)** Los logs se montan desde una carpeta de fuera del proyecto.
- **C)** `:ro` solo se puede usar en dos montajes por cada servicio.
- **D)** Los logs se cifran y necesitan permisos de escritura de root.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Configuración y webs solo se leen; en logs Nginx tiene que escribir.

Solo lectura impide que el contenedor modifique la configuración.

*Fuente: P2.1 Enunciado · apartado 4*

</details>

#### 90. Tienes Nginx en Docker con tres sitios. `curl -I` devuelve `Server: nginx/1.30.4` y quieres que en todos salga solo `Server: nginx`. ¿Qué haces?

- **A)** Montar conf.d en solo lectura para que nadie pueda leer la versión.
- **B)** Poner `server_name _;` en el sitio marcado como default_server y recargar.
- **C)** Poner `server_tokens off;` en un fichero de conf.d (contexto http) y recargar.
- **D)** Cambiar la imagen a `nginx:alpine`, que no incluye el número de versión.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Poner `server_tokens off;` en un fichero de conf.d (contexto http) y recargar.

Lo que va en conf.d queda dentro de http y lo heredan todos los server.

*Fuente: P2.1 Enunciado · apartado 4*

</details>

#### 91. Nginx corre en Docker con `./nginx/conf.d` montada desde la VM. Añades `add_header X-Alumno "Ana Pérez";` dentro del server de estatico.conf. ¿Qué haces para que la cabecera aparezca en `curl -I`?

- **A)** `docker compose up -d`, porque cambia una cabecera.
- **B)** `docker compose restart php`, porque la añade PHP.
- **C)** Nada: el montaje hace que Nginx lo lea al momento.
- **D)** `exec web nginx -t` y `exec web nginx -s reload`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** `exec web nginx -t` y `exec web nginx -s reload`.

Las páginas se ven al instante; la configuración se carga al arrancar o recargar.

*Fuente: P2.1 Enunciado · apartado 4 (R1)*

</details>

#### 92. En un proyecto Compose, el servicio web (Nginx) publica `"80:80"` y el servicio php (`php:8.4-fpm-alpine`) no tiene `ports`. ¿Por qué no hace falta publicarlo?

- **A)** PHP-FPM no escucha en ningún puerto: usa un socket compartido.
- **B)** Docker no permite publicar puertos de las imágenes alpine.
- **C)** Solo lo necesita web por la red interna; no publicar es más seguro.
- **D)** `depends_on` ya publica el 9000 de php en la VM automáticamente.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Solo lo necesita web por la red interna; no publicar es más seguro.

Solo publica puertos lo que debe verse desde fuera.

*Fuente: P2.1 Enunciado · apartado 5*

</details>

#### 93. Nginx (servicio web) pasa los .php a PHP-FPM (servicio php). Una página index.php muestra `gethostname()`, el nombre del contenedor que ejecuta el código. Lo comparas con `docker compose exec web hostname` y `docker compose exec php hostname`. ¿Cuál coincide?

- **A)** Los dos: cada contenedor ejecuta una mitad del script.
- **B)** Ninguno: el código PHP lo ejecuta el navegador del anfitrión.
- **C)** El de web: Nginx ejecuta el código y PHP-FPM lo comprueba.
- **D)** El de php: Nginx le pasa el script a PHP-FPM por FastCGI.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El de php: Nginx le pasa el script a PHP-FPM por FastCGI.

gethostname() devuelve el nombre del contenedor donde se ejecuta.

*Fuente: P2.1 Enunciado · apartado 5 (R2)*

</details>

#### 94. Nginx y PHP-FPM tienen sus límites de subida por defecto. Subes con curl un fichero de 3 MB a un formulario PHP. ¿Qué código HTTP obtienes y quién frena la subida?

- **A)** 413, Nginx (client_max_body_size de 1 MB).
- **B)** 502, Nginx, porque PHP-FPM cierra la conexión.
- **C)** 500, PHP-FPM (post_max_size de 8 MB).
- **D)** 200, PHP (upload_max_filesize de 2 MB).

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 413, Nginx (client_max_body_size de 1 MB).

Nginx corta la petición antes de llegar a PHP.

*Fuente: P2.1 Enunciado · apartado 6*

</details>

#### 95. Pones `client_max_body_size 10m;` en Nginx, pero PHP sigue con sus valores por defecto (`upload_max_filesize = 2M`, `post_max_size = 8M`). Subes 3 MB a un script PHP que informa del resultado. ¿Qué obtienes?

- **A)** 200 y «Subida correcta», porque los dos límites bastan.
- **B)** 413 y «Subida correcta», porque ya pasó por Nginx.
- **C)** 413 y «El fichero llegó incompleto» tras cortarse.
- **D)** 200 y «Rechazada por PHP: supera upload_max_filesize».

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 200 y «Rechazada por PHP: supera upload_max_filesize».

La página carga, pero el fichero no llega: lo frena PHP.

*Fuente: P2.1 Enunciado · apartado 6*

</details>

#### 96. Para ampliar los límites de subida cambias `client_max_body_size` en un .conf de Nginx y creas `php/uploads.ini`, que montas en el servicio php con una línea nueva en compose.yaml. ¿Por qué lo de Nginx basta con recargar y lo de PHP exige `docker compose up -d`?

- **A)** Añadiste un montaje al servicio php en compose.yaml: hay que recrearlo.
- **B)** Los .ini solo se leen cuando se descarga de nuevo la imagen de PHP.
- **C)** PHP-FPM no admite recargas y siempre hay que borrar su imagen.
- **D)** `nginx -s reload` recarga PHP, pero solo si el fichero ya existía.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Añadiste un montaje al servicio php en compose.yaml: hay que recrearlo.

Cambias compose.yaml → up -d.

*Fuente: P2.1 Enunciado · apartado 6 (R3)*

</details>

#### 97. Nginx tiene `client_max_body_size 10m;` y PHP, `upload_max_filesize = 10M` y `post_max_size = 10M`. Subes un fichero de 12 MB a un formulario PHP. ¿Quién lo frena primero?

- **A)** PHP-FPM, con un 502 Bad Gateway.
- **B)** Ninguno: 12 MB entra en el margen de post_max_size.
- **C)** Nginx, con un 413 Request Entity Too Large.
- **D)** PHP, con «Rechazada por PHP: supera upload_max_filesize».

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Nginx, con un 413 Request Entity Too Large.

La petición pasa primero por Nginx, que la corta.

*Fuente: P2.1 Enunciado · apartado 6 (validación)*

</details>

#### 98. Has montado tu configuración en un contenedor Nginx, pero al abrir tu sitio desde el anfitrión aparece «Welcome to nginx!» en lugar de tu página. ¿Qué revisas?

- **A)** Los permisos de la carpeta sites con `chmod -R a+rX sites`.
- **B)** Que tu usuario esté en el grupo docker de la VM.
- **C)** Que el puerto 9000 del servicio php esté publicado.
- **D)** Que conf.d esté montada y que el nombre coincida con server_name.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Que conf.d esté montada y que el nombre coincida con server_name.

Tabla «Si algo no sale».

*Fuente: P2.1 Enunciado · apartado 10*

</details>

#### 99. Añadiste en compose.yaml el montaje `./php/uploads.ini:/usr/local/etc/php/conf.d/uploads.ini:ro` antes de crear el fichero. Ahora `uploads.ini` aparece como una carpeta en la VM. ¿Cómo se arregla?

- **A)** Renombrar la carpeta a uploads.ini.d y recargar Nginx.
- **B)** `docker compose down`, borrar la carpeta, crear el fichero y `up -d`.
- **C)** `docker compose exec php touch /usr/local/etc/php/conf.d/uploads.ini`.
- **D)** `chmod 644 uploads.ini` y después `docker compose restart php`.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** `docker compose down`, borrar la carpeta, crear el fichero y `up -d`.

Lo montaste antes de crearlo: Docker creó una carpeta.

*Fuente: P2.1 Enunciado · apartado 10*

</details>

#### 100. Quieres comprobar que tu proyecto Docker Compose es reproducible, es decir, que no depende de nada hecho a mano dentro de los contenedores. ¿Qué haces?

- **A)** Ejecutando `docker compose config --quiet` sin errores.
- **B)** Subiendo el .zip a Moodle y volviéndolo a descargar en la VM.
- **C)** `docker compose down` y `up -d`: si todo funciona igual, lo es.
- **D)** Reiniciando la VM con todos los contenedores en marcha.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `docker compose down` y `up -d`: si todo funciona igual, lo es.

Y el .zip se hace sin la carpeta logs.

*Fuente: P2.1 Enunciado · apartado 7*

</details>

#### 101. Desde la propia VM pruebas el sitio `php.ana.dpl.test` con `curl http://localhost/subir.php` y te responde otro sitio distinto. ¿Qué falta en la orden?

- **A)** Enviar la cabecera del sitio con `-H "Host: php.ana.dpl.test"`.
- **B)** Usar 127.0.0.1 en lugar de localhost, que Docker no resuelve.
- **C)** Publicar el puerto 9000 del servicio php para llegar a PHP-FPM.
- **D)** Añadir el sitio al /etc/hosts del contenedor web y recargar.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Enviar la cabecera del sitio con `-H "Host: php.ana.dpl.test"`.

Con localhost, Nginx recibe `Host: localhost` y responde el default_server. Desde la VM, la cabecera Host la pones tú.

*Fuente: P2.1 Enunciado · apartado 6*

</details>

---

## P2.2 · Teoría · Control de acceso y autenticación básica

#### 102. ¿Qué código devuelve Nginx cuando falla cada comprobación?

- **A)** IP no permitida → 403; autenticación fallida → 401.
- **B)** IP no permitida → 401; autenticación fallida → 403.
- **C)** Las dos → 401, porque ambas piden que te identifiques.
- **D)** Las dos → 403, con distinto texto en el log de errores.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** IP no permitida → 403; autenticación fallida → 401.

El 401 invita a volver a intentarlo («identifícate»); el 403 es definitivo.

*Fuente: P2.2 Teoría · apartado 1*

</details>

#### 103. Un usuario ya identificado intenta borrar un informe y la aplicación se lo impide porque no tiene ese rol. ¿Qué es eso?

- **A)** Autenticación básica; responde 407.
- **B)** Autenticación; responde 401.
- **C)** Control de acceso por IP; responde 403.
- **D)** Autorización; suele responder 403.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Autorización; suele responder 403.

Autorización: «ya sé quién eres: ¿puedes hacer esto?». Suele hacerla la aplicación con roles y permisos.

*Fuente: P2.2 Teoría · apartado 1*

</details>

#### 104. ¿Qué reciben 192.168.56.66 y 192.168.56.1?

```nginx
location /admin/ {
    deny 192.168.56.66;
    allow 192.168.56.0/24;
    deny all;
}
```

- **A)** Los dos reciben 403, por el deny all final.
- **B)** 192.168.56.66 → 403; 192.168.56.1 → pasa.
- **C)** 192.168.56.66 → pasa; 192.168.56.1 → 403.
- **D)** Los dos pasan, porque están en la red 192.168.56.0/24.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** 192.168.56.66 → 403; 192.168.56.1 → pasa.

Se aplica la primera regla que coincide: para .66 es la ①; para .1, la ②.

*Fuente: P2.2 Teoría · apartado 2*

</details>

#### 105. Con `allow 192.168.56.0/24; deny all;`, ¿qué recibe una petición desde 192.168.57.3?

- **A)** 403: no está en la red permitida y la decide deny all.
- **B)** Pasa: deny all solo afecta a las IP públicas.
- **C)** Pasa: 192.168.57.3 cae dentro de la máscara /24.
- **D)** 401: Nginx le pide que se identifique con usuario.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 403: no está en la red permitida y la decide deny all.

/24 = las 256 direcciones que empiezan por 192.168.56.

*Fuente: P2.2 Teoría · apartado 2 · pregunta 1*

</details>

#### 106. Escribes `allow 192.168.56.0/24;` en /admin/ pero olvidas el `deny all;` final. ¿Qué pasa?

- **A)** Nginx no arranca: allow exige un deny detrás.
- **B)** Solo entra la red permitida: deny all va implícito.
- **C)** Entran todos: si ninguna regla coincide, Nginx deja pasar.
- **D)** No entra nadie: sin deny all, Nginx deniega por defecto.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Entran todos: si ninguna regla coincide, Nginx deja pasar.

Es uno de los dos errores típicos.

*Fuente: P2.2 Teoría · apartado 2*

</details>

#### 107. Pides tu web desde la propia VM con `curl http://localhost/` y en el log aparece 172.18.0.1. ¿Por qué no 127.0.0.1 ni 192.168.56.10?

- **A)** Docker traduce siempre la IP de origen a la del propio contenedor web.
- **B)** La petición entra al contenedor por la puerta de enlace de la red de Docker.
- **C)** Nginx registra la IP de su contenedor en lugar de la del cliente.
- **D)** localhost se resuelve como 172.18.0.1 en el fichero hosts de la VM.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La petición entra al contenedor por la puerta de enlace de la red de Docker.

Desde el anfitrión, Docker conserva la IP de origen (192.168.56.1).

*Fuente: P2.2 Teoría · apartado 3*

</details>

#### 108. Mañana ponen un proxy inverso delante de tu Nginx. ¿Qué pasa con la regla `allow 192.168.56.0/24; deny all;`?

- **A)** Sigue funcionando igual, porque el proxy conserva siempre la IP del cliente original.
- **B)** Todas llegan con la IP del proxy y la regla deja de distinguir clientes, salvo con realip.
- **C)** Nginx la ignora automáticamente en cuanto detecta que hay un proxy delante.
- **D)** Bloquea a todos los clientes, porque los proxies inversos usan siempre IPv6.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Todas llegan con la IP del proxy y la regla deja de distinguir clientes, salvo con realip.

La IP de origen es la del último salto.

*Fuente: P2.2 Teoría · apartado 3*

</details>

#### 109. ¿Por qué `location ~ /\. { deny all; }` protege también `/admin/.git/config`, aunque exista `location /admin/`?

- **A)** Porque /admin/ está declarado como prefijo prioritario ^~.
- **B)** Porque está escrita antes que el bloque /admin/ en el fichero.
- **C)** Porque deny all se hereda a todos los location del server.
- **D)** Porque es una expresión regular y gana a los prefijos normales.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Porque es una expresión regular y gana a los prefijos normales.

Si /admin/ fuera ^~, la regex no se comprobaría. La barra invertida hace que el punto signifique «un punto».

*Fuente: P2.2 Teoría · apartado 4*

</details>

#### 110. ¿Qué mensajes se cruzan la primera vez que un navegador entra en una zona con autenticación básica?

- **A)** GET → 403 → GET con la contraseña cifrada → 200 OK.
- **B)** GET → 401 con WWW-Authenticate → GET con Authorization → 200.
- **C)** GET → 302 a /login → POST con el usuario → 200 con cookie.
- **D)** GET con Authorization → 200 → Set-Cookie → GET con Cookie.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** GET → 401 con WWW-Authenticate → GET con Authorization → 200.

Dos viajes: el primero para enterarse de que hace falta, el segundo con las credenciales.

*Fuente: P2.2 Teoría · apartado 5*

</details>

#### 111. Después de identificarte una vez en /informes/, ¿cómo sabe Nginx en las siguientes peticiones que eres tú?

- **A)** Nginx crea una cookie de sesión tras el primer 200 y la comprueba después.
- **B)** El navegador envía un token que Nginx generó y envió junto con el 401.
- **C)** El navegador repite Authorization en cada petición; no hay sesión ni cookie.
- **D)** Nginx recuerda la IP del cliente identificado durante los siguientes 30 minutos.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** El navegador repite Authorization en cada petición; no hay sesión ni cookie.

Por eso no hay «cerrar sesión» ni caducidad.

*Fuente: P2.2 Teoría · apartados 5 y 11*

</details>

#### 112. En una línea del .htpasswd, `ana:$apr1$gXLC03C3$G602iXGP…`, ¿qué es `gXLC03C3`?

- **A)** La contraseña de ana cifrada con la clave privada del servidor.
- **B)** El identificador del grupo 101 al que pertenece el fichero.
- **C)** La sal, que hace distintos los resúmenes de dos contraseñas iguales.
- **D)** Los primeros caracteres de la contraseña codificados en Base64.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La sal, que hace distintos los resúmenes de dos contraseñas iguales.

`$apr1$` es el algoritmo; después, la sal y el resumen.

*Fuente: P2.2 Teoría · apartado 6*

</details>

#### 113. Creas dos usuarios con `htpasswd -nb … > nginx/auth/.htpasswd` dos veces seguidas. ¿Qué pasa?

- **A)** Quedan los dos usuarios, porque `>` añade al final del fichero.
- **B)** Docker da error al intentar escribir dos veces el mismo fichero.
- **C)** Queda solo el segundo: `>` sobrescribe; el segundo debía ir con `>>`.
- **D)** El fichero queda vacío, porque las dos órdenes se anulan entre sí.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Queda solo el segundo: `>` sobrescribe; el segundo debía ir con `>>`.

`>` crea el fichero (borra lo que hubiera); `>>` añade.

*Fuente: P2.2 Teoría · apartado 6*

</details>

#### 114. ¿Por qué el .htpasswd se guarda en `nginx/auth/` y no dentro de `sites/intranet/`?

- **A)** Lo que está en la carpeta del sitio se puede pedir por URL.
- **B)** Nginx solo busca ficheros de contraseñas en /etc/nginx/auth.
- **C)** El grupo 101 no tiene acceso a la carpeta sites/ del proyecto.
- **D)** sites/ es de solo lectura y Nginx necesita escribir el fichero.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Lo que está en la carpeta del sitio se puede pedir por URL.

Se monta en solo lectura en /etc/nginx/auth.

*Fuente: P2.2 Teoría · apartado 6*

</details>

#### 115. Das de alta un usuario nuevo en el .htpasswd. ¿Hace falta recargar Nginx?

- **A)** Sí: con `nginx -s reload`, porque se carga al arrancar.
- **B)** Sí: con `docker compose up -d`, porque está montado.
- **C)** No: Nginx lee el fichero en cada petición.
- **D)** Sí: con `restart web`, porque cambian los permisos.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** No: Nginx lee el fichero en cada petición.

Cambiar la configuración, en cambio, sí exige recargar.

*Fuente: P2.2 Teoría · apartado 7*

</details>

#### 116. Una zona devuelve 500 solo cuando envías contraseña, y 401 si no la envías. ¿Qué esperas ver en el log de errores?

- **A)** `password mismatch`: la contraseña no coincide con el resumen.
- **B)** `user "ana" was not found`: el usuario no está en el fichero.
- **C)** `failed (13: Permission denied)`: Nginx no puede leer el fichero.
- **D)** `access forbidden by rule`: tu IP no está entre las permitidas.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `failed (13: Permission denied)`: Nginx no puede leer el fichero.

Revisa el grupo 101 y los permisos 640. Si el fichero no existe, el código es 403.

*Fuente: P2.2 Teoría · apartado 8*

</details>

#### 117. ¿Qué código devuelve Nginx si el fichero de contraseñas indicado en auth_basic_user_file no existe en el contenedor?

- **A)** 401
- **B)** 500
- **C)** 403
- **D)** 404

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 403

En el log: `failed (2: No such file or directory)`. Si existe pero no se puede leer: 500.

*Fuente: P2.2 Teoría · apartado 8*

</details>

#### 118. Con `satisfy any`, una IP no permitida y sin credenciales, ¿qué recibe? ¿Y con `satisfy all`?

- **A)** Con any, 200; con all, 403.
- **B)** Con any, 403; con all, 401.
- **C)** Con any, 401; con all, 403.
- **D)** Con any, 403; con all, 403.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Con any, 401; con all, 403.

Tabla de satisfy del apartado 9.

*Fuente: P2.2 Teoría · apartado 9*

</details>

#### 119. Con `satisfy any`, una petición desde una IP permitida y sin credenciales, ¿qué recibe?

- **A)** 200: la IP basta.
- **B)** 401: falta la contraseña.
- **C)** 403: hacen falta las dos.
- **D)** 302: redirige al formulario.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 200: la IP basta.

Con satisfy all recibiría 401.

*Fuente: P2.2 Teoría · apartado 9*

</details>

#### 120. ¿Cuál es el valor por defecto de satisfy?

- **A)** none
- **B)** first
- **C)** any
- **D)** all

<details><summary>Ver respuesta</summary>

**Respuesta: D)** all

Si hay IP y autenticación en la misma zona, por defecto se exigen las dos.

*Fuente: P2.2 Teoría · apartado 9*

</details>

#### 121. Con `limit_req zone=acceso burst=3 nodelay;` y `rate=5r/m`, lanzas peticiones seguidas desde la misma IP. ¿Cuántas pasan antes de que se rechace una?

- **A)** 4
- **B)** 5
- **C)** 3
- **D)** 8

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 4

Pasan las cuatro primeras y la quinta se rechaza (una más la ráfaga de 3).

*Fuente: P2.2 Teoría · apartado 10*

</details>

#### 122. Con `limit_req_status 429;`, ¿qué reciben las peticiones rechazadas? ¿Y sin esa línea?

- **A)** 503 Service Unavailable; sin ella, 429.
- **B)** 429 Too Many Requests en los dos casos.
- **C)** 429 Too Many Requests; sin ella, 503.
- **D)** 401 Unauthorized; sin ella, 403 Forbidden.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 429 Too Many Requests; sin ella, 503.

En el log queda `limiting requests, excess: … by zone "acceso"`.

*Fuente: P2.2 Teoría · apartado 10*

</details>

#### 123. ¿Cuál de estas es una limitación real de la autenticación básica?

- **A)** Necesita una base de datos y cookies de sesión para poder funcionar.
- **B)** Cifra la contraseña con una clave que hay que renovar cada mes.
- **C)** No hay cierre de sesión ni caducidad, y los usuarios se editan a mano.
- **D)** No funciona con curl ni con scripts: solo con la ventana del navegador.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** No hay cierre de sesión ni caducidad, y los usuarios se editan a mano.

Lo bueno: dos líneas, un fichero y cualquier cliente.

*Fuente: P2.2 Teoría · apartado 11*

</details>

#### 124. ¿Cuál de estas afirmaciones sobre el control de acceso en Nginx es FALSA?

- **A)** «El 401 invita a identificarse; el 403 es definitivo».
- **B)** «En allow y deny, Nginx aplica la regla más específica».
- **C)** «La IP de origen que ve Nginx es la del último salto».
- **D)** «Base64 solo codifica la contraseña, no la cifra».

<details><summary>Ver respuesta</summary>

**Respuesta: B)** «En allow y deny, Nginx aplica la regla más específica».

Nginx aplica la primera regla que coincide, por orden.

*Fuente: P2.2 Teoría · apartado 12*

</details>

---

## P2.2 · Enunciado · Zona privada: quién entra

#### 125. Tienes en marcha el proyecto `~/p21-ana`, que publica el puerto 80. Lo copias a `~/p22-ana` y haces allí `docker compose up -d` sin parar el primero. ¿Qué pasa?

- **A)** Funciona, porque p22-ana reutiliza los mismos contenedores de p21-ana.
- **B)** Funciona: Docker reparte el puerto 80 entre los dos proyectos en marcha.
- **C)** Falla con «port is already allocated»: los dos proyectos quieren el puerto 80.
- **D)** Falla, porque Docker solo admite un compose.yaml en marcha por usuario.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Falla con «port is already allocated»: los dos proyectos quieren el puerto 80.

Antes hay que liberar el puerto con `docker compose down` en ~/p21-ana.

*Fuente: P2.2 Enunciado · apartados 2 y 9*

</details>

#### 126. Pones `allow 192.168.56.0/24; deny all;` en el `location /admin/` de la intranet. Pides /admin/ con curl desde la propia VM y obtienes 403. ¿Qué línea aparece en el log de errores?

- **A)** `user "ana" was not found`
- **B)** `open() "/var/www/intranet/admin" failed (2: No such file…)`
- **C)** `access forbidden by rule, client: 172.18.0.1`
- **D)** `password mismatch, client: 192.168.56.1`

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `access forbidden by rule, client: 172.18.0.1`

Desde el anfitrión (192.168.56.1) entra.

*Fuente: P2.2 Enunciado · apartado 3*

</details>

#### 127. Recibes 403 en /admin/ también desde el anfitrión, aunque has puesto `allow 192.168.56.0/24`. ¿Qué haces?

- **A)** Cambiar `deny all` por `deny 0.0.0.0` para que solo afecte a Internet.
- **B)** Añadir satisfy any para que el anfitrión entre con contraseña.
- **C)** Mirar en el log con qué IP llega tu anfitrión y ajustar el allow.
- **D)** Reiniciar la VM para que Docker conserve la IP de origen.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Mirar en el log con qué IP llega tu anfitrión y ajustar el allow.

Las reglas se aplican sobre la IP que ve Nginx: antes de escribir una regla, mira el log.

*Fuente: P2.2 Enunciado · apartado 9*

</details>

#### 128. La carpeta de un sitio contiene el fichero oculto `.notas-internas.txt` y la configuración no tiene ninguna regla para ficheros ocultos. ¿Qué pasa si lo pides con curl desde el anfitrión?

- **A)** Se lee: Nginx sirve también los ficheros ocultos de la carpeta del sitio.
- **B)** 404: los ficheros ocultos no se montan dentro del contenedor web.
- **C)** 401: Nginx pide contraseña para cualquier fichero oculto del sitio.
- **D)** 403: Nginx nunca sirve ficheros cuyo nombre empieza por un punto.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Se lee: Nginx sirve también los ficheros ocultos de la carpeta del sitio.

Después de la regla, 403.

*Fuente: P2.2 Enunciado · apartado 3*

</details>

#### 129. ¿Qué cambia entre `allow 192.168.56.1;` y `allow 192.168.56.0/24;`?

- **A)** La segunda solo es válida cuando el bloque usa satisfy any.
- **B)** Son equivalentes, porque Nginx completa la máscara que falta.
- **C)** La primera, solo ese equipo; la segunda, las 256 direcciones 192.168.56.x.
- **D)** La primera, toda la red; la segunda, solo la puerta de enlace de la red.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La primera, solo ese equipo; la segunda, las 256 direcciones 192.168.56.x.

Notación CIDR.

*Fuente: P2.2 Enunciado · apartado 3 (validación)*

</details>

#### 130. Creas `nginx/auth/.htpasswd` y añades en compose.yaml el montaje `./nginx/auth:/etc/nginx/auth:ro`. ¿Por qué no basta con recargar Nginx?

- **A)** Hay un montaje nuevo en compose.yaml y hay que recrear el contenedor.
- **B)** Los permisos 640 solo se aplican cuando se recrea la imagen.
- **C)** auth_basic es un módulo dinámico que solo se carga al arrancar.
- **D)** Nginx solo lee el .htpasswd en el momento de crear el contenedor.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Hay un montaje nuevo en compose.yaml y hay que recrear el contenedor.

Cambias compose.yaml → up -d.

*Fuente: P2.2 Enunciado · apartado 4*

</details>

#### 131. Tras `sudo chgrp 101 nginx/auth/.htpasswd && chmod 640 …`, `ls -l` muestra `-rw-r----- 1 alumno 101`. ¿Quién puede leer el fichero?

- **A)** Solo root, porque el grupo 101 es un grupo de sistema.
- **B)** El propietario (alumno) y el grupo 101 (nginx); nadie más.
- **C)** Cualquier usuario de la VM, porque es de solo lectura.
- **D)** Solo el usuario nginx, porque 640 excluye al propietario.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** El propietario (alumno) y el grupo 101 (nginx); nadie más.

rw- propietario · r-- grupo · --- otros.

*Fuente: P2.2 Enunciado · apartado 4*

</details>

#### 132. La zona /informes/ tiene autenticación básica y el usuario ana existe en el .htpasswd. Haces `curl -I -u ana:otra-cosa http://intranet.ana.dpl.test/informes/`. ¿Qué obtienes y qué dice el log de errores?

- **A)** 403, y `access forbidden by rule`.
- **B)** 401, y `user "ana" was not found`.
- **C)** 500, y `Permission denied`.
- **D)** 401, y `password mismatch`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 401, y `password mismatch`.

Si el usuario no existe: `was not found`.

*Fuente: P2.2 Enunciado · apartados 4 y 9*

</details>

#### 133. La intranet tiene `location /informes/ { auth_basic "Informes"; … }` y `location /informes/publico/ { auth_basic off; }`. ¿Qué devuelve `curl -I …/informes/publico/` sin credenciales?

- **A)** 401, porque hereda la autenticación de /informes/.
- **B)** 403, porque está dentro de una zona protegida.
- **C)** 200, porque ese location tiene `auth_basic off;`.
- **D)** 404, porque publico no tiene index.html.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 200, porque ese location tiene `auth_basic off;`.

auth_basic off corta la herencia.

*Fuente: P2.2 Enunciado · apartado 4*

</details>

#### 134. Desde el anfitrión (192.168.56.1) entras con curl en una zona con autenticación básica como usuaria ana. Con el formato de log por defecto, ¿cómo aparece la petición en el log de acceso?

- **A)** `ana - 192.168.56.1 [16/Nov/2026:09:58:03 …] "GET /informes/" 200`
- **B)** `192.168.56.1 - - [16/Nov/2026:09:58:03 …] "GET /informes/ HTTP/1.1" 401`
- **C)** `192.168.56.1 - YW5hOkxhbnBhcm90ZTIwMjY= [16/Nov/2026…] 200`
- **D)** `192.168.56.1 - ana [16/Nov/2026:09:58:03 …] "GET /informes/ HTTP/1.1" 200`

<details><summary>Ver respuesta</summary>

**Respuesta: D)** `192.168.56.1 - ana [16/Nov/2026:09:58:03 …] "GET /informes/ HTTP/1.1" 200`

El usuario autenticado ($remote_user) va en el tercer campo.

*Fuente: P2.2 Enunciado · apartado 4*

</details>

#### 135. /admin/ tiene `satisfy all; allow 192.168.56.0/24; deny all;` y autenticación básica. Desde la propia VM, que Nginx ve como 172.18.0.1, envías una contraseña correcta. ¿Qué recibes y por qué?

- **A)** 500: Nginx no puede comparar contraseñas desde la VM.
- **B)** 200: la contraseña correcta es suficiente para entrar.
- **C)** 401: Nginx vuelve a pedir la contraseña al cliente.
- **D)** 403: su IP no está permitida y la contraseña no le sirve.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 403: su IP no está permitida y la contraseña no le sirve.

Con satisfy all hacen falta las dos condiciones.

*Fuente: P2.2 Enunciado · apartado 5 (R3)*

</details>

#### 136. /admin/ tiene `satisfy any; allow 192.168.56.0/24; deny all;` y autenticación básica. Desde la propia VM (172.18.0.1), ¿qué obtienes sin credenciales y con credenciales correctas?

- **A)** 401 sin credenciales; 200 con ellas.
- **B)** 403 en los dos casos.
- **C)** 403 sin credenciales; 401 con ellas.
- **D)** 200 en los dos casos.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 401 sin credenciales; 200 con ellas.

Con any basta una condición: la IP no vale, pero la contraseña sí.

*Fuente: P2.2 Enunciado · apartado 5*

</details>

#### 137. /admin/ exige IP permitida y contraseña (`satisfy all`). Borras el fichero .htpasswd y pides /admin/ con credenciales desde el anfitrión, cuya IP está permitida. ¿Qué devuelve?

- **A)** 500, porque no puede leer el fichero.
- **B)** 200, porque la IP ya está permitida.
- **C)** 401, porque no puede encontrar al usuario.
- **D)** 403, y en el log `No such file or directory`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 403, y en el log `No such file or directory`.

Si Nginx no encuentra el fichero de contraseñas, responde 403.

*Fuente: P2.2 Enunciado · apartado 5 (validación) · Teoría apartado 8*

</details>

#### 138. Entraste desde el navegador en una zona con autenticación básica. Después cambias el .htpasswd, recargas la página y el navegador ya no te pide la contraseña. ¿Por qué?

- **A)** El navegador guarda una cookie de sesión que le envió Nginx.
- **B)** El .htpasswd solo se vuelve a leer después de `nginx -s reload`.
- **C)** Nginx guarda la contraseña en su caché durante una hora completa.
- **D)** El navegador la recuerda hasta cerrarlo: usa una ventana privada o curl.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El navegador la recuerda hasta cerrarlo: usa una ventana privada o curl.

Tabla «Si algo no sale».

*Fuente: P2.2 Enunciado · apartado 9*

</details>

#### 139. Añades un tercer sitio, `intranet.ana.dpl.test`, al mismo Nginx, pero al pedirlo desde el anfitrión responde tu sitio estático. ¿Qué revisas?

- **A)** Que el nombre coincida con server_name y esté en el fichero hosts del anfitrión.
- **B)** Que el .htpasswd tenga permisos 640 y pertenezca al grupo 101 del contenedor.
- **C)** Que el sitio estático tenga `deny all` para los nombres que no son suyos.
- **D)** Que la intranet tenga su propio contenedor Nginx publicado también en el 80.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Que el nombre coincida con server_name y esté en el fichero hosts del anfitrión.

Si el nombre no coincide con ningún server_name, responde el default_server.

*Fuente: P2.2 Enunciado · apartado 9*

</details>

---

## P2.3 · Teoría · Nginx, PHP y MariaDB en Docker

#### 140. ¿Por qué el servicio db no tiene `ports` y aun así PHP puede conectarse a él?

- **A)** MariaDB publica el 3306 en la VM automáticamente en cuanto el healthcheck da healthy.
- **B)** PHP se conecta a MariaDB por un socket compartido en /tmp entre los dos contenedores.
- **C)** Están en la red interna de Compose y php llega a `db:3306` por el nombre del servicio.
- **D)** depends_on crea un túnel privado entre php y db que no necesita publicar puertos.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Están en la red interna de Compose y php llega a `db:3306` por el nombre del servicio.

Una base de datos accesible desde fuera es uno de los fallos de seguridad más habituales.

*Fuente: P2.3 Teoría · apartado 1*

</details>

#### 141. ¿Qué afirmación sobre MariaDB y MySQL es correcta?

- **A)** Son incompatibles: hay que reescribir las consultas al pasar de una a la otra.
- **B)** MariaDB usa el puerto 5432 y necesita un conector distinto de pdo_mysql para PHP.
- **C)** MySQL es la continuación libre de MariaDB y no entiende el SQL estándar.
- **D)** Hablan el mismo protocolo y usan el 3306: una app escrita para una funciona con la otra.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Hablan el mismo protocolo y usan el 3306: una app escrita para una funciona con la otra.

MariaDB nació como continuación libre de MySQL.

*Fuente: P2.3 Teoría · apartado 1*

</details>

#### 142. ¿Qué variable de la imagen de MariaDB NO debería usar la aplicación para conectarse?

- **A)** MARIADB_PASSWORD
- **B)** MARIADB_USER
- **C)** MARIADB_DATABASE
- **D)** MARIADB_ROOT_PASSWORD

<details><summary>Ver respuesta</summary>

**Respuesta: D)** MARIADB_ROOT_PASSWORD

La aplicación usa un usuario propio con permisos solo sobre su base de datos, no root.

*Fuente: P2.3 Teoría · apartado 2*

</details>

#### 143. ¿Por qué compose.yaml escribe `MARIADB_PASSWORD: ${MARIADB_PASSWORD}` en lugar de la contraseña?

- **A)** MariaDB no acepta contraseñas escritas directamente en un fichero YAML.
- **B)** Compose toma el valor de .env y así compose.yaml se comparte sin secretos.
- **C)** Las llaves cifran la contraseña antes de pasarla al contenedor de la base de datos.
- **D)** Así la contraseña se genera de nuevo en cada arranque del servicio db.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Compose toma el valor de .env y así compose.yaml se comparte sin secretos.

Con `docker compose config` ves el resultado ya sustituido.

*Fuente: P2.3 Teoría · apartado 2*

</details>

#### 144. ¿Qué diferencia hay entre `docker compose down` y `docker compose down -v`?

- **A)** down -v solo muestra más información; los dos hacen lo mismo.
- **B)** down borra los volúmenes; down -v solo para los contenedores.
- **C)** down borra las imágenes; down -v borra también ./sites.
- **D)** down conserva el volumen; down -v lo borra también.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** down conserva el volumen; down -v lo borra también.

down -v es la forma de empezar de cero… y de perderlo todo si te equivocas de carpeta.

*Fuente: P2.3 Teoría · apartado 3*

</details>

#### 145. ¿Qué diferencia de declaración hay entre un bind mount y un volumen con nombre en compose.yaml?

- **A)** Se declaran igual en el servicio; solo cambia la carpeta de destino dentro.
- **B)** El bind mount necesita la sección `volumes:` del final y el volumen con nombre no.
- **C)** El volumen con nombre se declara en el servicio y en la sección `volumes:` del final.
- **D)** El volumen con nombre no va en compose.yaml: se crea con docker volume create.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** El volumen con nombre se declara en el servicio y en la sección `volumes:` del final.

Los volúmenes se ven con `docker volume ls`.

*Fuente: P2.3 Teoría · apartado 3*

</details>

#### 146. Cambias `init.sql` después del primer arranque y haces `docker compose up -d`. ¿Qué pasa?

- **A)** Se ejecuta de nuevo al arrancar y añade a la tabla las filas que sean nuevas.
- **B)** MariaDB no arranca, porque detecta que el fichero ha cambiado desde la creación.
- **C)** Se ejecuta de nuevo y borra de la tabla las filas que ya no están en el fichero.
- **D)** Nada: init.sql solo se ejecuta con el volumen vacío; hace falta `down -v` y `up -d`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Nada: init.sql solo se ejecuta con el volumen vacío; hace falta `down -v` y `up -d`.

Mito: «Cambio init.sql, reinicio y listo».

*Fuente: P2.3 Teoría · apartado 4*

</details>

#### 147. Cambias MARIADB_PASSWORD en .env y haces `up -d`. La aplicación deja de conectar con «Access denied». ¿Por qué?

- **A)** Porque PHP guarda en caché la contraseña antigua hasta que se reinicia la VM.
- **B)** Porque la contraseña nueva tiene caracteres especiales que YAML no puede admitir.
- **C)** La base ya existía con la contraseña antigua: las variables solo se leen con el volumen vacío.
- **D)** Porque .env solo se lee al construir la imagen, y para eso hace falta `up -d --build`.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La base ya existía con la contraseña antigua: las variables solo se leen con el volumen vacío.

Se arregla vaciando el volumen: `down -v` y `up -d`.

*Fuente: P2.3 Teoría · apartados 2 y 4*

</details>

#### 148. ¿Qué problema resuelve `condition: service_healthy` que no resuelve un depends_on sencillo?

- **A)** Espera a que db esté lista para conexiones; el sencillo solo ordena el arranque.
- **B)** Hace que php y db compartan la misma red interna sin necesidad de nombres.
- **C)** Reinicia db automáticamente si se cae mientras la aplicación está funcionando.
- **D)** Impide que db arranque mientras el servicio php no esté en marcha del todo.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Espera a que db esté lista para conexiones; el sencillo solo ordena el arranque.

Que un contenedor esté Up no significa que su programa ya atienda.

*Fuente: P2.3 Teoría · apartado 5*

</details>

#### 149. El healthcheck de db tiene `interval: 5s` y `retries: 20`. ¿Cuánto tiempo, como mínimo, tarda en declararse unhealthy si nunca responde?

- **A)** 3 segundos, el valor de timeout.
- **B)** 20 segundos (un intento por segundo).
- **C)** Unos 100 segundos (20 intentos cada 5 s).
- **D)** 5 segundos, tras el primer fallo.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Unos 100 segundos (20 intentos cada 5 s).

20 fallos × 5 s. El estado se ve en `docker compose ps`.

*Fuente: P2.3 Teoría · apartado 5*

</details>

#### 150. Instalas pdo_mysql con `docker compose exec php docker-php-ext-install pdo_mysql` y funciona. ¿Por qué no es una solución?

- **A)** Se pierde al recrear el contenedor; el Dockerfile se reconstruye siempre igual.
- **B)** exec no tiene permisos suficientes para instalar extensiones de PHP.
- **C)** Instalada así, la extensión no es compatible con el protocolo de MariaDB.
- **D)** docker-php-ext-install solo funciona durante el build y exec da un error.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Se pierde al recrear el contenedor; el Dockerfile se reconstruye siempre igual.

Lo que se instala en un contenedor se pierde con él.

*Fuente: P2.3 Teoría · apartado 6*

</details>

#### 151. En el Dockerfile `FROM php:8.4-fpm-alpine` + `RUN docker-php-ext-install pdo_mysql`, ¿cuándo se ejecuta el RUN?

- **A)** Cada vez que PHP-FPM recibe una petición a un .php.
- **B)** Al construir la imagen; el resultado queda guardado en ella.
- **C)** Solo la primera vez que PHP se conecta a la base de datos.
- **D)** Cada vez que arranca el contenedor php del proyecto.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Al construir la imagen; el resultado queda guardado en ella.

Se construye con `docker compose build` o `up -d --build`.

*Fuente: P2.3 Teoría · apartado 6*

</details>

#### 152. Tras tocar el Dockerfile, ¿qué orden lo aplica?

- **A)** docker compose restart php
- **B)** docker compose up -d
- **C)** docker compose exec web nginx -s reload
- **D)** docker compose up -d --build

<details><summary>Ver respuesta</summary>

**Respuesta: D)** docker compose up -d --build

`up -d` sin --build reutiliza la imagen ya construida.

*Fuente: P2.3 Teoría · apartado 6*

</details>

#### 153. En db.php, ¿por qué la cadena de conexión usa `host=db`?

- **A)** Es el nombre del servicio, que Docker resuelve en la red interna.
- **B)** Es el nombre del volumen con nombre donde se guardan los datos.
- **C)** Es un alias de localhost que Docker crea dentro del contenedor php.
- **D)** MariaDB solo acepta conexiones que lleguen al host llamado db.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Es el nombre del servicio, que Docker resuelve en la red interna.

Ni localhost ni una IP.

*Fuente: P2.3 Teoría · apartado 7*

</details>

#### 154. El script de inicio de sesión busca al usuario con `prepare('SELECT … FROM usuarios WHERE usuario = ?')` y después `execute([$usuario])`. ¿Por qué se hace así?

- **A)** Porque PDO no permite ejecutar consultas que no lleven parámetros.
- **B)** Para evitar la inyección SQL: lo que escribe el usuario no se interpreta como SQL.
- **C)** Para cifrar el nombre de usuario antes de enviarlo al servidor de MariaDB.
- **D)** Para que la consulta sea más rápida cuando el mismo usuario entra varias veces.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Para evitar la inyección SQL: lo que escribe el usuario no se interpreta como SQL.

Con el hueco ?, el dato viaja aparte.

*Fuente: P2.3 Teoría · apartado 7*

</details>

#### 155. En el hash `$2y$12$W1arFLXx5T37afcI22ncLO…`, ¿qué significa `12`?

- **A)** La versión de PHP que lo generó.
- **B)** La longitud de la contraseña original.
- **C)** El número de usuario en la tabla.
- **D)** El coste: 2¹² vueltas del algoritmo.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El coste: 2¹² vueltas del algoritmo.

$2y$ = bcrypt · 12 = coste · luego la sal (22 caracteres) y el resumen.

*Fuente: P2.3 Teoría · apartado 8*

</details>

#### 156. Las contraseñas se guardan en la tabla con `password_hash($clave, PASSWORD_DEFAULT)`. Dos usuarios tienen la misma contraseña. ¿Sus hashes son iguales?

- **A)** Sí: el mismo dato da siempre el mismo hash, como con SHA-256.
- **B)** No, porque el hash incluye dentro el nombre de cada usuario.
- **C)** No: password_hash usa una sal al azar y cada vez sale un hash distinto.
- **D)** Sí, salvo que los dos usuarios tengan roles distintos en la tabla.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** No: password_hash usa una sal al azar y cada vez sale un hash distinto.

password_verify lee del propio hash el algoritmo, el coste y la sal.

*Fuente: P2.3 Teoría · apartado 8*

</details>

#### 157. ¿Por qué se usa bcrypt en lugar de MD5 o SHA-1 para guardar contraseñas?

- **A)** Ocupa menos espacio en la tabla que un resumen MD5 o SHA-1.
- **B)** MD5 y SHA-1 no se pueden guardar en una columna de MariaDB.
- **C)** Es reversible y permite recuperar la contraseña si el usuario la olvida.
- **D)** Es lento a propósito: probar millones de contraseñas se vuelve inviable.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Es lento a propósito: probar millones de contraseñas se vuelve inviable.

Para un usuario la espera no se nota; para un atacante, sí.

*Fuente: P2.3 Teoría · apartado 8*

</details>

#### 158. ¿Qué lleva la cookie de sesión INTRANET?

- **A)** El usuario y la contraseña en Base64, igual que la autenticación básica.
- **B)** El usuario y el rol, cifrados con la clave privada del servidor web.
- **C)** Solo un identificador al azar; los datos están en un fichero del contenedor php.
- **D)** El hash bcrypt de la contraseña del usuario, para comprobarlo en cada petición.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Solo un identificador al azar; los datos están en un fichero del contenedor php.

Mito: «la cookie guarda mi usuario».

*Fuente: P2.3 Teoría · apartado 9*

</details>

#### 159. ¿Qué protege el atributo HttpOnly de una cookie?

- **A)** Que la cookie solo viaje por HTTPS.
- **B)** Que caduque al cerrar el navegador.
- **C)** Que no se envíe desde otros sitios.
- **D)** Que JavaScript no pueda leer la cookie.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Que JavaScript no pueda leer la cookie.

Secure = solo HTTPS (falta en el laboratorio) · SameSite=Lax = no desde otros sitios.

*Fuente: P2.3 Teoría · apartado 9*

</details>

#### 160. En el laboratorio, la cookie de sesión no lleva el atributo Secure. ¿Qué riesgo supone?

- **A)** JavaScript puede modificar el rol que va guardado dentro de la cookie.
- **B)** Viaja por HTTP: quien capture la cookie puede entrar con esa sesión.
- **C)** Ninguno: el atributo Secure solo afecta a cookies de terceros.
- **D)** La sesión caduca cada pocos segundos y hay que volver a entrar.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Viaja por HTTP: quien capture la cookie puede entrar con esa sesión.

El laboratorio va por HTTP; en producción, Secure y HTTPS.

*Fuente: P2.3 Teoría · apartado 9*

</details>

#### 161. ¿Qué diferencia hay entre la autenticación básica y el formulario con sesión?

- **A)** Básica: comprueba PHP y viaja una cookie cada vez. Sesión: comprueba Nginx contra el fichero .htpasswd.
- **B)** Las dos envían usuario y contraseña en cada petición, pero la sesión las cifra antes con TLS.
- **C)** En las dos comprueba Nginx, pero solo la sesión permite cambiar la contraseña desde la propia web.
- **D)** Básica: comprueba Nginx y viajan las credenciales cada vez. Sesión: comprueba la app y viaja un identificador.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Básica: comprueba Nginx y viajan las credenciales cada vez. Sesión: comprueba la app y viaja un identificador.

La básica sirve para zonas técnicas con pocos usuarios; la sesión, para usuarios de verdad.

*Fuente: P2.3 Teoría · apartado 10*

</details>

#### 162. ¿Por qué hace falta auth_request para proteger /docs/ si las páginas PHP ya comprueban la sesión?

- **A)** PHP no puede leer las cookies cuando la petición no se hace con el método POST.
- **B)** auth_request cifra los ficheros de /docs/ antes de enviarlos al navegador.
- **C)** Los PDF, imágenes y HTML los sirve Nginx directamente, sin pasar por PHP.
- **D)** Nginx no puede servir ningún fichero estático sin preguntar antes a PHP-FPM.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Los PDF, imágenes y HTML los sirve Nginx directamente, sin pasar por PHP.

Nginx no sabe leer la sesión, pero sabe preguntar.

*Fuente: P2.3 Teoría · apartado 11*

</details>

#### 163. Con auth_request, ¿qué hace Nginx según el código que devuelve el script?

- **A)** 2xx → sirve; 401 y 403 → al cliente; otro código → 500.
- **B)** 401 → sirve el fichero; 2xx → pide la contraseña.
- **C)** Siempre sirve el fichero y anota el código en el log.
- **D)** 200 → sirve; cualquier otro código → 404 al cliente.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** 2xx → sirve; 401 y 403 → al cliente; otro código → 500.

Es «el contrato». Con error_page 401 = @login, el 401 se convierte en una redirección al formulario.

*Fuente: P2.3 Teoría · apartado 11*

</details>

#### 164. ¿Para qué sirve `fastcgi_pass_request_body off;` en el location /_auth?

- **A)** Impide que PHP devuelva un cuerpo en la respuesta de la subpetición a /_auth.
- **B)** Cifra el cuerpo de la petición original antes de pasársela a PHP por FastCGI.
- **C)** Evita que Nginx anote la subpetición interna en el log de acceso del sitio.
- **D)** La subpetición viaja sin cuerpo: a PHP le bastan las cabeceras, con la cookie.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** La subpetición viaja sin cuerpo: a PHP le bastan las cabeceras, con la cookie.

La subpetición solo necesita la cookie.

*Fuente: P2.3 Teoría · apartado 11*

</details>

#### 165. Con `location /lib/ { deny all; }` (sin ^~) y un bloque `location ~ \.php$`, ¿qué pasa al pedir `/lib/db.php`?

- **A)** Nginx no arranca por la ambigüedad entre los dos bloques.
- **B)** 404, porque los dos bloques coinciden y se anulan entre sí.
- **C)** Lo atiende `~ \.php$`: se ejecuta, y la regla deny ni se mira.
- **D)** Lo atiende `/lib/`: 403, porque deny all tiene más prioridad.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Lo atiende `~ \.php$`: se ejecuta, y la regla deny ni se mira.

En un sitio con PHP, toda zona protegida por prefijo lleva ^~.

*Fuente: P2.3 Teoría · apartado 12*

</details>

---

## P2.3 · Enunciado · Usuarios en una tabla

#### 166. Creas tu usuario en la tabla a mano, con el cliente mariadb, pero no lo añades a init.sql. Otra persona arranca tu proyecto en su máquina con la base de datos vacía. ¿Qué pasa?

- **A)** Tu usuario existe, porque Compose copia el volumen de datos junto con el proyecto.
- **B)** Tu usuario no existe: con el volumen vacío solo se crea lo que está en init.sql.
- **C)** Tu usuario existe, porque MariaDB guarda los usuarios dentro de la propia imagen.
- **D)** MariaDB no arranca, porque detecta usuarios que faltan en init.sql.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Tu usuario no existe: con el volumen vacío solo se crea lo que está en init.sql.

Lo que no está en un fichero, no existe: init.sql es la receta de la base de datos.

*Fuente: P2.3 Enunciado · apartado 1*

</details>

#### 167. En compose.yaml, ¿dónde va la sección `volumes: datos_db:`?

- **A)** Dentro del servicio php, porque es quien usa los datos.
- **B)** En el fichero .env, junto a las contraseñas.
- **C)** Dentro del servicio db, al mismo nivel que image.
- **D)** Sin sangría, al nivel de services, al final del fichero.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Sin sangría, al nivel de services, al final del fichero.

En el servicio db se usa como `datos_db:/var/lib/mysql`.

*Fuente: P2.3 Enunciado · apartado 3*

</details>

#### 168. Tu proyecto está en la carpeta `p23-ana` y su compose.yaml declara el volumen `datos_db`. `docker volume ls` muestra `local p23-ana_datos_db`. ¿De dónde sale ese nombre?

- **A)** Del nombre del contenedor db seguido de un número de instancia.
- **B)** Del valor de MARIADB_DATABASE que hay escrito en el fichero .env.
- **C)** Del nombre del proyecto (la carpeta) seguido del nombre del volumen.
- **D)** Del nombre de la imagen de MariaDB seguido del de la base de datos.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Del nombre del proyecto (la carpeta) seguido del nombre del volumen.

Compose antepone el nombre del proyecto, igual que con los contenedores.

*Fuente: P2.3 Enunciado · apartado 3*

</details>

#### 169. Tu usuario está en init.sql y, además, insertas a mano una fila «prueba» con el cliente mariadb. Haces `down` + `up -d` y después `down -v` + `up -d`. ¿Qué encuentras en la tabla?

- **A)** down: desaparece «prueba». down -v: desaparece también tu usuario de la tabla.
- **B)** down y down -v: siguen las dos, porque el volumen no se borra nunca.
- **C)** down: siguen las dos. down -v: «prueba» desaparece y tu usuario vuelve con init.sql.
- **D)** down: desaparecen las dos. down -v: vuelven las dos desde el volumen anterior.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** down: siguen las dos. down -v: «prueba» desaparece y tu usuario vuelve con init.sql.

down conserva el volumen; down -v lo vacía y se vuelve a ejecutar init.sql.

*Fuente: P2.3 Enunciado · apartado 3*

</details>

#### 170. El sitio de la intranet solo tiene `location / { try_files $uri $uri/ =404; }`, sin ningún bloque para PHP. Pides `estado.php` con curl y recibes el texto `<?php // Página de prueba…`. ¿Por qué?

- **A)** Falta pdo_mysql, y PHP muestra su código fuente cuando no puede conectar.
- **B)** La intranet aún no tiene bloque PHP y Nginx entrega el código como texto.
- **C)** El fichero tiene permisos de lectura para todos y Nginx se niega a ejecutarlo.
- **D)** PHP-FPM está caído y Nginx devuelve el fichero tal cual como respaldo.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** La intranet aún no tiene bloque PHP y Nginx entrega el código como texto.

Después de añadir el bloque, aparece «le falta la extensión pdo_mysql».

*Fuente: P2.3 Enunciado · apartado 4*

</details>

#### 171. El servicio php monta `./sites/php:/var/www/php:ro`, pero ahora también debe ejecutar los .php de la intranet, que Nginx ve en `/var/www/intranet`. ¿Por qué se cambia su montaje a `./sites:/var/www:ro`?

- **A)** Porque así el contenedor php puede leer el .htpasswd de la intranet de la 2.2.
- **B)** Porque Docker no permite montar una subcarpeta de sites en un segundo servicio.
- **C)** Porque PHP-FPM necesita escribir en todas las carpetas del proyecto para las sesiones.
- **D)** Porque php tiene que ver los ficheros de la intranet en la misma ruta que web.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Porque php tiene que ver los ficheros de la intranet en la misma ruta que web.

Si no: «File not found.» en la intranet.

*Fuente: P2.3 Enunciado · apartados 4 y 10*

</details>

#### 172. Un sitio protege `location /admin/` y `location /informes/` con reglas de acceso y, ahora, añade un bloque `location ~ \.php$`. ¿Por qué conviene cambiar las zonas protegidas a `location ^~ /admin/` y `location ^~ /informes/`?

- **A)** Porque ^~ es obligatorio en todas las zonas en cuanto el sitio usa auth_request.
- **B)** Sin ^~, cualquier .php de esas zonas lo atendería la regex y se saltaría la protección.
- **C)** Porque con ^~ Nginx sirve más deprisa los ficheros estáticos de esas tres zonas.
- **D)** Porque sin ^~ Nginx no permite usar auth_basic dentro de un bloque de prefijo normal.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Sin ^~, cualquier .php de esas zonas lo atendería la regex y se saltaría la protección.

Las expresiones regulares ganan a los prefijos normales.

*Fuente: P2.3 Enunciado · apartado 4*

</details>

#### 173. ¿Por qué hay que ejecutar `nginx -s reload` en web después de `up -d --build` del servicio php?

- **A)** php es un contenedor nuevo y Nginx guarda la IP antigua del servicio.
- **B)** El reload es lo que construye de verdad la imagen de PHP.
- **C)** Nginx tiene que cargar el módulo pdo_mysql que trae la imagen nueva.
- **D)** El build de php borra la configuración que Nginx tenía cargada.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** php es un contenedor nuevo y Nginx guarda la IP antigua del servicio.

Si no: 502 Bad Gateway tras recrear php.

*Fuente: P2.3 Enunciado · apartados 4 y 10*

</details>

#### 174. En compose.yaml del servicio php aparecen `build: ./php` e `image: p23-ana-php`. ¿Qué indica cada uno?

- **A)** build: la imagen base de la que se parte; image: la carpeta con el código PHP.
- **B)** build: el nombre del contenedor; image: la red interna a la que se conecta.
- **C)** build: dónde está el Dockerfile; image: el nombre de la imagen construida.
- **D)** build: el registro donde se publicará; image: la etiqueta de versión de PHP.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** build: dónde está el Dockerfile; image: el nombre de la imagen construida.

`docker images | grep p23` muestra la imagen construida.

*Fuente: P2.3 Enunciado · apartado 4*

</details>

#### 175. En un proyecto con web, php y db, el código PHP se conecta con `getenv('DB_PASS')` y en ningún fichero PHP hay contraseñas. ¿Dónde está escrita la contraseña y por qué camino llega?

- **A)** En el Dockerfile de PHP, que la copia dentro de la imagen al construirla.
- **B)** En una constante de lib/db.php que PHP lee cada vez que abre una conexión.
- **C)** En .env → `${MARIADB_PASSWORD}` en compose.yaml → variable DB_PASS → getenv().
- **D)** En init.sql, que el contenedor php lee al arrancar para conectarse a db.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** En .env → `${MARIADB_PASSWORD}` en compose.yaml → variable DB_PASS → getenv().

En ningún fichero PHP hay una contraseña escrita.

*Fuente: P2.3 Enunciado · apartado 4 (R2)*

</details>

#### 176. `curl -i -c cookies.txt -d 'usuario=ana&clave=Lanzarote2026' …/login.php` devuelve un 302. ¿Qué hacen `-c` y `-b` en curl?

- **A)** -c cifra la petición con TLS; -b la envía en formato binario.
- **B)** -c crea el usuario en la tabla; -b lo borra al terminar.
- **C)** -c guarda las cookies que envía el servidor; -b las devuelve después.
- **D)** -c cierra la conexión al terminar; -b la reabre con la cookie.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** -c guarda las cookies que envía el servidor; -b las devuelve después.

Así curl se comporta como el navegador.

*Fuente: P2.3 Enunciado · apartado 5*

</details>

#### 177. Inicias sesión en una intranet PHP (sesiones de PHP por defecto) y guardas la cookie con `curl -c`. Después recreas el contenedor con `docker compose up -d --force-recreate php` y repites la petición con la cookie. ¿Qué pasa?

- **A)** La sesión sigue, porque la cookie INTRANET lleva dentro el usuario y el rol.
- **B)** La sesión sigue, porque PHP guarda las sesiones en una tabla de la base de datos.
- **C)** La sesión se pierde: los ficheros /tmp/sess_… estaban en el contenedor recreado.
- **D)** La cookie se renueva sola con un identificador nuevo que sigue siendo válido.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La sesión se pierde: los ficheros /tmp/sess_… estaban en el contenedor recreado.

Si se recrea el contenedor, se pierden todas las sesiones.

*Fuente: P2.3 Enunciado · apartado 5 · Teoría apartado 9*

</details>

#### 178. El formulario de acceso de la intranet responde exactamente igual cuando el usuario no existe que cuando la contraseña es incorrecta. ¿Por qué?

- **A)** Para no revelar qué usuarios existen en la tabla.
- **B)** Porque password_verify devuelve el mismo error en ambos.
- **C)** Porque el código 401 no admite mensajes distintos.
- **D)** Porque PHP no puede distinguir entre los dos errores.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Para no revelar qué usuarios existen en la tabla.

Es la pregunta final de R3.

*Fuente: P2.3 Enunciado · apartado 5 (R3)*

</details>

#### 179. Una intranet protege sus páginas PHP con sesión, pero `/docs/` contiene páginas HTML que Nginx sirve directamente, sin ninguna regla de acceso. ¿Qué devuelve `curl …/docs/` sin sesión?

- **A)** 302 al formulario, porque login.php protege toda la intranet.
- **B)** 403, porque la carpeta /docs/ no tiene un index.php propio.
- **C)** 401, porque la intranet ya tiene autenticación básica de la 2.2.
- **D)** 200: los HTML de /docs/ los sirve Nginx sin pasar por PHP.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** 200: los HTML de /docs/ los sirve Nginx sin pasar por PHP.

Es «el hueco» que cierra la Parte 4.

*Fuente: P2.3 Enunciado · apartado 6*

</details>

#### 180. `/docs/` tiene `auth_request /_auth;` y `error_page 401 = @login;`, y `@login` hace `return 302 /login.php;`. Sin sesión, el script de /_auth responde 401. ¿Qué devuelve `curl …/docs/` sin cookie?

- **A)** 401 con la cabecera WWW-Authenticate, como auth_basic.
- **B)** 200, porque la subpetición a /_auth no lleva la cookie.
- **C)** 302 a /login.php: el 401 se convierte en una redirección.
- **D)** 403, porque no hay ninguna sesión asociada a la cookie.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 302 a /login.php: el 401 se convierte en una redirección.

Con sesión, 200.

*Fuente: P2.3 Enunciado · apartado 6*

</details>

#### 181. `/docs/direccion/` usa auth_request con un script que recibe `ROL_REQUERIDO admin` y responde 403 si el usuario no tiene ese rol. Entras con un usuario de rol «usuario». ¿Qué devuelve `/docs/direccion/`?

- **A)** 302 al formulario: invitado no tiene una sesión válida.
- **B)** 403: auth.php pide el rol admin y el usuario no lo tiene.
- **C)** 401: falta el rol dentro de la cookie de sesión.
- **D)** 200: cualquier sesión iniciada basta para entrar.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** 403: auth.php pide el rol admin y el usuario no lo tiene.

Eso ya es autorización.

*Fuente: P2.3 Enunciado · apartado 6*

</details>

#### 182. El `location = /_auth` que usa auth_request lleva la directiva `internal;`. ¿Qué pasa si alguien pide /_auth desde el navegador?

- **A)** 403: está dentro de la carpeta protegida lib/.
- **B)** 401: no envías la cookie de sesión en la petición.
- **C)** 404: está marcada como internal y solo la usa Nginx.
- **D)** 204: auth.php contesta siempre sin cuerpo.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** 404: está marcada como internal y solo la usa Nginx.

Fila /_auth de la tabla de la Parte 4.

*Fuente: P2.3 Enunciado · apartado 6 · Teoría apartado 11*

</details>

#### 183. `/docs/` está protegida con auth_request, que pregunta a un script PHP si hay sesión. Un usuario con sesión pide /docs/. ¿Cuántas peticiones recibe PHP y qué devuelve?

- **A)** Una, la del fichero, que PHP lee del disco y envía.
- **B)** Ninguna: Nginx comprueba la cookie en la base de datos.
- **C)** Dos, la subpetición y la del fichero, con 200 en las dos.
- **D)** Una, la subpetición a /_auth (204); el fichero lo sirve Nginx.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Una, la subpetición a /_auth (204); el fichero lo sirve Nginx.

PHP decide y Nginx obedece.

*Fuente: P2.3 Enunciado · apartado 6 (R4)*

</details>

#### 184. Todos los usuarios de la tabla entran menos el tuyo. `SELECT usuario, LENGTH(clave_hash) FROM usuarios;` da 60 para todos y 59 para el tuyo. ¿Qué pasa?

- **A)** La columna clave_hash solo admite 59 caracteres y hay que ampliarla.
- **B)** Tu contraseña es demasiado corta y bcrypt la recorta a 59 caracteres.
- **C)** El coste de tu hash es menor que el de los demás usuarios de la tabla.
- **D)** El hash se pegó incompleto (debe medir 60): corrige init.sql y haz down -v.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** El hash se pegó incompleto (debe medir 60): corrige init.sql y haz down -v.

password_hash siempre da 60 caracteres. Cuidado con los $ en la shell.

*Fuente: P2.3 Enunciado · apartado 10*

</details>

#### 185. `/docs/` usa auth_request hacia `/_auth`, que ejecuta lib/auth.php. Ahora `/docs/` devuelve 500 y el log dice `auth request unexpected status`. ¿Qué revisas?

- **A)** El atributo HttpOnly de la cookie de sesión.
- **B)** Los permisos 640 y el grupo 101 del .htpasswd.
- **C)** El healthcheck del servicio db en compose.yaml.
- **D)** La ruta de lib/auth.php en el location /_auth.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** La ruta de lib/auth.php en el location /_auth.

Cualquier código que no sea 2xx, 401 o 403 se convierte en 500.

*Fuente: P2.3 Enunciado · apartado 10*

</details>

#### 186. php no arranca y el log dice `getaddrinfo for db failed`. ¿Causa?

- **A)** Falta la extensión pdo_mysql en la imagen de PHP.
- **B)** La contraseña escrita en .env no es la correcta.
- **C)** El servicio no se llama db, o DB_HOST no vale db.
- **D)** El volumen datos_db está lleno y no admite más datos.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** El servicio no se llama db, o DB_HOST no vale db.

Tabla «Si algo no sale».

*Fuente: P2.3 Enunciado · apartado 10*

</details>

#### 187. En un proyecto real, ¿por qué el fichero .env no se sube al repositorio Git y compose.yaml sí?

- **A)** Porque Compose deja de leer .env si está dentro de un repositorio.
- **B)** Porque .env se genera solo al hacer `docker compose up -d`.
- **C)** Porque Git no admite ficheros cuyo nombre empieza por un punto.
- **D)** Porque .env lleva las contraseñas; compose.yaml solo tiene `${…}`.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Porque .env lleva las contraseñas; compose.yaml solo tiene `${…}`.

Así compose.yaml se puede compartir y los secretos quedan aparte.

*Fuente: P2.3 Teoría · apartado 2*

</details>

---

## P2.4 · Teoría · Módulos, HTTPS, logs e imagen propia

#### 188. ¿Por qué gzip no aparece en la salida de `nginx -V` y, sin embargo, funciona?

- **A)** Es un módulo dinámico y solo aparece al listar la carpeta /etc/nginx/modules/.
- **B)** Viene de serie: nginx -V solo muestra lo añadido (--with-…) o quitado al compilar.
- **C)** La compresión la aporta Docker al publicar el puerto, no el propio Nginx.
- **D)** nginx -V solo muestra los módulos que se están usando en ese momento.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Viene de serie: nginx -V solo muestra lo añadido (--with-…) o quitado al compilar.

Lo mismo pasa con access o auth_basic.

*Fuente: P2.4 Teoría · apartado 1*

</details>

#### 189. ¿Por qué `gzip_types` no incluye image/jpeg ni image/png?

- **A)** Los navegadores no saben descomprimir imágenes con gzip.
- **B)** Las imágenes ya las comprime el módulo image_filter.
- **C)** gzip solo funciona con ficheros de texto de menos de 1 MB.
- **D)** Esos formatos ya están comprimidos: no se ganaría nada.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Esos formatos ya están comprimidos: no se ganaría nada.

text/html va siempre; los demás tipos hay que nombrarlos.

*Fuente: P2.4 Teoría · apartado 2*

</details>

#### 190. ¿Para qué sirve la cabecera `Vary: Accept-Encoding` que activa gzip_vary?

- **A)** Para indicar al cliente el nivel de compresión gzip que se ha aplicado.
- **B)** Para que el navegador elija entre los formatos de compresión gzip y brotli.
- **C)** Para que el servidor varíe el tamaño de cada fragmento según el cliente.
- **D)** Para que una caché no dé la versión comprimida a quien no la entiende.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Para que una caché no dé la versión comprimida a quien no la entiende.

El servidor responde Content-Encoding: gzip si ha comprimido.

*Fuente: P2.4 Teoría · apartado 2*

</details>

#### 191. ¿Por qué se usa `gzip_comp_level 5` y no 9?

- **A)** El nivel 9 solo funciona cuando la conexión usa HTTP/2.
- **B)** Los navegadores no saben descomprimir el nivel 9.
- **C)** A partir de 5 apenas se gana y se gasta mucha más CPU.
- **D)** El nivel 9 desactiva gzip_min_length en todos los sitios.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** A partir de 5 apenas se gana y se gasta mucha más CPU.

De 1 (rápido) a 9 (máxima compresión).

*Fuente: P2.4 Teoría · apartado 2*

</details>

#### 192. En la salida de stub_status, `accepts` vale 152 y `handled` vale 148. ¿Qué indica?

- **A)** 4 de las peticiones devolvieron un error 404 Not Found al cliente.
- **B)** Hay 4 conexiones esperando en keep-alive en este mismo momento.
- **C)** 4 clientes no enviaron la cabecera Host obligatoria en su petición.
- **D)** Se agotó worker_connections: hubo conexiones aceptadas sin atender.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Se agotó worker_connections: hubo conexiones aceptadas sin atender.

Normalmente accepts y handled coinciden.

*Fuente: P2.4 Teoría · apartado 3*

</details>

#### 193. ¿Por qué stub_status escucha en `127.0.0.1:8080` y el 8080 no se publica?

- **A)** Docker no permite publicar el puerto 8080 cuando ya están publicados el 80 y el 443.
- **B)** stub_status no puede funcionar en el puerto 80 junto a los demás sitios del servidor.
- **C)** Escuchando solo en local, Nginx consume menos memoria al calcular los contadores.
- **D)** Los contadores son internos: solo se consultan desde dentro, como el HEALTHCHECK.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Los contadores son internos: solo se consultan desde dentro, como el HEALTHCHECK.

Desde el anfitrión, http://192.168.56.10:8080/nginx_status no responde.

*Fuente: P2.4 Teoría · apartado 3*

</details>

#### 194. ¿Qué tres cosas comprueba el navegador para aceptar el certificado de un servidor?

- **A)** Que el certificado esté versionado en Git, que tenga una CSR y que no lleve comodín.
- **B)** Que la clave sea RSA de 4096 bits, que la conexión use TLS 1.3 y que haya cabecera HSTS.
- **C)** Que el servidor tenga HTTP/2, que el CN coincida con el dominio y que use el puerto 443.
- **D)** Que la firma lleve a una CA de su almacén, que el nombre esté en el certificado y las fechas.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Que la firma lleve a una CA de su almacén, que el nombre esté en el certificado y las fechas.

Además, el servidor demuestra en el saludo que tiene la clave privada.

*Fuente: P2.4 Teoría · apartado 4*

</details>

#### 195. Tu certificado tiene en el SAN solo `*.ana.dpl.test`. ¿Qué pasa al abrir https://ana.dpl.test?

- **A)** Funciona: el navegador mira el CN y no el SAN.
- **B)** Funciona: el comodín incluye el dominio sin subdominio.
- **C)** Aviso de certificado: el comodín no cubre ana.dpl.test.
- **D)** Funciona, pero solo cuando la conexión usa HTTP/2.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Aviso de certificado: el comodín no cubre ana.dpl.test.

Por eso el SAN lleva los dos: ana.dpl.test y *.ana.dpl.test.

*Fuente: P2.4 Teoría · apartado 5*

</details>

#### 196. ¿Para qué vale el comodín `*.ana.dpl.test`?

- **A)** Para cualquier dominio que termine en .dpl.test o en .test.
- **B)** Para intranet.ana.dpl.test, pero no para a.b.ana.dpl.test.
- **C)** Para ana.dpl.test y para intranet.ana.dpl.test, pero no más.
- **D)** Para a.b.ana.dpl.test y también para intranet.ana.dpl.test.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Para intranet.ana.dpl.test, pero no para a.b.ana.dpl.test.

Un comodín cubre exactamente un nivel.

*Fuente: P2.4 Teoría · apartado 5*

</details>

#### 197. ¿Qué es una CSR?

- **A)** La clave privada de la CA, con la que se firman los certificados del servidor.
- **B)** El certificado ya firmado que envía Nginx a cada cliente en el saludo TLS.
- **C)** Una petición de firma con la clave pública y los nombres; no es secreta.
- **D)** La lista de certificados revocados que publica la CA para que se consulte.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Una petición de firma con la clave pública y los nombres; no es secreta.

La CA la firma con ca.key y devuelve el .crt del servidor.

*Fuente: P2.4 Teoría · apartado 5*

</details>

#### 198. ¿Qué comprueba `openssl verify -CAfile ca.crt ana.dpl.test.crt`?

- **A)** Que la clave privada corresponde al certificado.
- **B)** Que el certificado no ha caducado ni está revocado.
- **C)** Que la firma del certificado del servidor es de tu CA.
- **D)** Que el certificado incluye el nombre ana.dpl.test en el SAN.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Que la firma del certificado del servidor es de tu CA.

Para ver nombres y fechas: `openssl x509 -noout -subject -issuer -dates -ext subjectAltName`.

*Fuente: P2.4 Teoría · apartado 5*

</details>

#### 199. Un compañero te pide tu `ca.key` para «probar una cosa». ¿Qué podría hacer con ella?

- **A)** Solo descifrar el tráfico HTTPS que tú hayas grabado con Wireshark.
- **B)** Revocar tu certificado ante Let's Encrypt y el resto de CA públicas.
- **C)** Nada, porque la clave de la CA no sirve sin el fichero .htpasswd.
- **D)** Emitir certificados para cualquier nombre en los que confiarán tus equipos.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Emitir certificados para cualquier nombre en los que confiarán tus equipos.

ca.crt sí se reparte; ca.key nunca.

*Fuente: P2.4 Teoría · apartados 6 y 16*

</details>

#### 200. ¿Qué fichero se instala en cada cliente para que confíe en los certificados del laboratorio?

- **A)** ana.dpl.test.key
- **B)** ca.crt
- **C)** ana.dpl.test.csr
- **D)** ca.key

<details><summary>Ver respuesta</summary>

**Respuesta: B)** ca.crt

Tabla «Dónde vive cada fichero».

*Fuente: P2.4 Teoría · apartado 6*

</details>

#### 201. Con varios sitios en el 443, ¿cómo sabe Nginx a qué sitio va una conexión antes de descifrar la cabecera Host?

- **A)** Por la cookie de sesión que envía el navegador.
- **B)** Por el SNI: el nombre va en claro en el saludo TLS.
- **C)** Por la IP de destino, que es distinta en cada sitio.
- **D)** Por ALPN, que lleva el nombre del dominio pedido.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Por el SNI: el nombre va en claro en el saludo TLS.

Con un certificado comodín, todos usan el mismo.

*Fuente: P2.4 Teoría · apartado 7*

</details>

#### 202. El server de redirección usa `return 301 https://$host$request_uri;`. ¿Qué conserva cada variable?

- **A)** $host, el nombre pedido; $request_uri, la ruta con sus parámetros.
- **B)** $host, el puerto; $request_uri, el método HTTP.
- **C)** $host, la IP del servidor; $request_uri, solo la ruta sin parámetros.
- **D)** $host, la cookie; $request_uri, el fragmento #.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** $host, el nombre pedido; $request_uri, la ruta con sus parámetros.

Ejemplo: http://ana.dpl.test/contacto?x=1 → https://ana.dpl.test/contacto?x=1.

*Fuente: P2.4 Teoría · apartado 7*

</details>

#### 203. ¿Qué diferencia hay entre `TLS_RSA_WITH_AES_128_GCM_SHA256` y `ECDHE-RSA-AES128-GCM-SHA256`?

- **A)** TLS_RSA solo se usa en TLS 1.3 y ECDHE solo en las versiones TLS 1.0 y 1.1.
- **B)** Ninguna: son el mismo conjunto de cifrado escrito con dos notaciones distintas.
- **C)** ECDHE da secreto perfecto hacia delante; con TLS_RSA, robar la clave descifra lo grabado.
- **D)** ECDHE no cifra los datos de la sesión: solo autentica la identidad del servidor.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** ECDHE da secreto perfecto hacia delante; con TLS_RSA, robar la clave descifra lo grabado.

Robar la clave del servidor no sirve para el pasado con ECDHE.

*Fuente: P2.4 Teoría · apartado 8*

</details>

#### 204. ¿Qué tienen en común GCM y CHACHA20-POLY1305?

- **A)** Cifran y autentican a la vez (AEAD).
- **B)** Son modos antiguos con ataques conocidos.
- **C)** Solo funcionan con SSLv3.
- **D)** Son algoritmos de intercambio de claves.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Cifran y autentican a la vez (AEAD).

_CBC_SHA es el modo antiguo.

*Fuente: P2.4 Teoría · apartado 8*

</details>

#### 205. Desde Nginx 1.25.1, ¿cómo se activa HTTP/2?

- **A)** Con `listen 443 ssl http2;`.
- **B)** Con su propia directiva `http2 on;`, no en el listen.
- **C)** Con `ssl_protocols h2;`.
- **D)** Se activa solo al cargar el módulo con load_module.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Con su propia directiva `http2 on;`, no en el listen.

Se acuerda en el saludo con ALPN.

*Fuente: P2.4 Teoría · apartado 9*

</details>

#### 206. Pusiste `max-age=63072000` y después rompiste el certificado. ¿Qué ven tus usuarios?

- **A)** Nada: HSTS se desactiva automáticamente en cuanto el certificado deja de ser válido.
- **B)** Entrarán por HTTP, porque HSTS redirige al puerto 80 si falla el certificado.
- **C)** No podrán entrar ni aceptar el aviso durante 2 años, aunque quites la cabecera.
- **D)** Verán un aviso que podrán saltarse durante 63 días, hasta que caduque HSTS.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** No podrán entrar ni aceptar el aviso durante 2 años, aunque quites la cabecera.

Por eso en el laboratorio se usa max-age=300 (5 minutos).

*Fuente: P2.4 Teoría · apartado 9*

</details>

#### 207. Añades `add_header Cache-Control "no-store";` dentro de `location /docs/`. ¿Qué cabeceras pierde esa zona y cómo lo arreglas?

- **A)** Pierde solo HSTS; se arregla añadiendo el parámetro always a la nueva cabecera Cache-Control.
- **B)** Pierde todas las del server; se arregla con `include snippets/seguridad.conf;` en ese bloque.
- **C)** No pierde ninguna: las add_header de un location se suman siempre a las que trae el server.
- **D)** Pierde solo la CSP; se arregla moviendo la Content-Security-Policy al snippet de seguridad.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Pierde todas las del server; se arregla con `include snippets/seguridad.conf;` en ese bloque.

Las add_header se heredan en bloque.

*Fuente: P2.4 Teoría · apartado 10*

</details>

#### 208. ¿Por qué la Content-Security-Policy no va en el snippet de seguridad?

- **A)** Porque Nginx no admite la cabecera Content-Security-Policy dentro de un snippet.
- **B)** Para poder cambiarla en un bloque concreto, como el del informe, sin tocar las demás.
- **C)** Porque la CSP la envía PHP desde la aplicación, no Nginx desde la configuración.
- **D)** Porque la CSP solo se puede definir en nginx.conf, en el contexto http.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Para poder cambiarla en un bloque concreto, como el del informe, sin tocar las demás.

El informe necesita 'unsafe-inline' y 'unsafe-eval'; se relaja solo ahí.

*Fuente: P2.4 Teoría · apartado 10*

</details>

#### 209. Con `default-src 'self'`, ¿qué puede cargar la página?

- **A)** Cualquier script o estilo, siempre que llegue por HTTPS desde cualquier origen.
- **B)** Solo lo de su propio sitio, en ficheros aparte; nada escrito dentro del HTML.
- **C)** Cualquier recurso de los dominios que aparecen en el SAN del certificado.
- **D)** Solo imágenes del propio sitio; los scripts quedan bloqueados siempre.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Solo lo de su propio sitio, en ficheros aparte; nada escrito dentro del HTML.

Por eso el informe de GoAccess se queda en blanco.

*Fuente: P2.4 Teoría · apartado 10*

</details>

#### 210. En una línea con formato dpl aparece `urt=-`. ¿Qué significa?

- **A)** El log no pudo escribir el tiempo por falta de permisos en ./logs.
- **B)** La aplicación tardó más que proxy_read_timeout y no llegó a responder.
- **C)** El cliente cerró la conexión antes de recibir la respuesta completa.
- **D)** Nginx sirvió un fichero, redirigió o rechazó: no intervino la aplicación.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Nginx sirvió un fichero, redirigió o rechazó: no intervino la aplicación.

urt es lo que tardó la aplicación (PHP).

*Fuente: P2.4 Teoría · apartado 11*

</details>

#### 211. Aparece `unknown log format "dpl"` al recargar. ¿Por qué?

- **A)** El log_format tiene que leerse antes que los sitios: el fichero debe empezar por 00-.
- **B)** Falta cargar el módulo de logs con load_module en la primera línea de nginx.conf.
- **C)** Los nombres de formato tienen que ir siempre en mayúsculas, como DPL o COMBINED.
- **D)** log_format solo se admite en nginx.conf y nunca en un fichero de la carpeta conf.d.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** El log_format tiene que leerse antes que los sitios: el fichero debe empezar por 00-.

Los .conf se incluyen por orden alfabético.

*Fuente: P2.4 Teoría · apartado 11 · Enunciado apartado 11*

</details>

#### 212. Separando por espacios con awk, ¿qué campo de la línea de log es la ruta pedida?

- **A)** $1
- **B)** $9
- **C)** $7
- **D)** $3

<details><summary>Ver respuesta</summary>

**Respuesta: C)** $7

$1 IP · $3 usuario · $7 ruta · $9 código. Con -F'"', $6 es el navegador.

*Fuente: P2.4 Teoría · apartado 12*

</details>

#### 213. ¿Qué responde `grep ' 401 ' f | awk '{print $1, $3}' | sort | uniq -c`?

- **A)** Qué rutas devuelven un 401 y cuántas veces lo hace cada una.
- **B)** Qué IP prueban contraseñas, con qué usuario y cuántas veces.
- **C)** Cuántas peticiones hay de cada código de estado en el fichero.
- **D)** Qué navegadores o robots han fallado la contraseña y cuántas veces.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Qué IP prueban contraseñas, con qué usuario y cuántas veces.

Señal típica de fuerza bruta.

*Fuente: P2.4 Teoría · apartado 12*

</details>

#### 214. En el Dockerfile de la imagen propia, ¿por qué se hace `RUN rm /etc/nginx/conf.d/default.conf`?

- **A)** El HEALTHCHECK falla siempre si existe default.conf dentro de conf.d.
- **B)** default.conf contiene la clave privada de prueba que trae la imagen oficial.
- **C)** default.conf escucha en el 8080 y choca con el sitio de stub_status.
- **D)** Al copiar conf.d (y no montarlo), el sitio de bienvenida de la imagen se quedaría.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Al copiar conf.d (y no montarlo), el sitio de bienvenida de la imagen se quedaría.

Al montar conf.d lo tapabas; al copiar, no.

*Fuente: P2.4 Teoría · apartado 13*

</details>

#### 215. ¿Qué pasa si el HEALTHCHECK de la imagen falla?

- **A)** Nginx recarga su configuración automáticamente para intentar recuperarse.
- **B)** Pasa a (unhealthy); el orquestador puede reiniciarlo o dejar de enviarle tráfico.
- **C)** El contenedor sigue (healthy) hasta el siguiente arranque de la VM.
- **D)** Docker borra el contenedor y descarga de nuevo la imagen desde el registro.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Pasa a (unhealthy); el orquestador puede reiniciarlo o dejar de enviarle tráfico.

Docker ejecuta la orden cada 30 s.

*Fuente: P2.4 Teoría · apartado 13*

</details>

#### 216. Un secreto entró en un commit y luego lo borras y lo añades a .gitignore. ¿Qué hay que hacer?

- **A)** Cambiarlo: sigue en el historial aunque lo borres.
- **B)** Nada: .gitignore lo quita también del historial.
- **C)** Renombrar el fichero para que Git lo ignore.
- **D)** Hacer un commit vacío que lo sobrescriba.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Cambiarlo: sigue en el historial aunque lo borres.

Por eso el .gitignore se escribe el primer día.

*Fuente: P2.4 Teoría · apartado 14*

</details>

#### 217. ¿Cuál de estas afirmaciones es FALSA?

- **A)** «Una add_header en un location sustituye a las del server».
- **B)** «ca.crt se reparte; ca.key nunca».
- **C)** «Con el candado, la web es segura».
- **D)** «Para probar cambios, el montaje es más rápido que la imagen».

<details><summary>Ver respuesta</summary>

**Respuesta: C)** «Con el candado, la web es segura».

El candado solo dice que la conexión va cifrada con alguien que tiene un certificado válido.

*Fuente: P2.4 Teoría · apartado 16*

</details>

---

## P2.4 · Enunciado · De laboratorio a producción

#### 218. Antes de configurar gzip, `curl -s -H 'Accept-Encoding: gzip' … estilos.css` descarga 8164 bytes; después, 1724. ¿Qué ahorro aproximado supone?

- **A)** 21 %
- **B)** 79 %
- **C)** 47 %
- **D)** 64 %

<details><summary>Ver respuesta</summary>

**Respuesta: B)** 79 %

(8164 − 1724) / 8164 ≈ 0,79. Encaja con el 70-80 % de la teoría.

*Fuente: P2.4 Enunciado · apartado 3*

</details>

#### 219. Pones `gzip on;` en `nginx/conf.d/00-gzip.conf`, fuera de cualquier bloque server. ¿Por qué se aplica a los tres sitios del servidor?

- **A)** Lo de conf.d/ queda dentro de http, y los server lo heredan.
- **B)** conf.d se monta por separado en los tres contenedores.
- **C)** El prefijo 00- hace que se aplique a todos los puertos.
- **D)** gzip solo se puede activar en el contexto main de Nginx.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** Lo de conf.d/ queda dentro de http, y los server lo heredan.

Herencia: lo de http vale para todos los server.

*Fuente: P2.4 Enunciado · apartado 3 (validación)*

</details>

#### 220. stub_status está en un server con `listen 127.0.0.1:8080;` dentro del contenedor web, y el 8080 no se publica en compose.yaml. ¿Qué ocurre si abres `http://192.168.56.10:8080/nginx_status` desde el anfitrión?

- **A)** Muestra los contadores, porque stub_status no tiene ningún control de acceso.
- **B)** Devuelve 401 y pide el usuario y la contraseña de la intranet.
- **C)** No responde: escucha en 127.0.0.1 del contenedor y el 8080 no se publica.
- **D)** Redirige a https://192.168.56.10:8080/nginx_status por el server del 80.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** No responde: escucha en 127.0.0.1 del contenedor y el 8080 no se publica.

Es la evidencia E3.

*Fuente: P2.4 Enunciado · apartado 3*

</details>

#### 221. Tu proyecto está en `~/p24-ana` y creas la CA del laboratorio en `~/pki`, fuera de él. ¿Por qué?

- **A)** Porque Docker no deja montar una carpeta llamada pki en un proyecto.
- **B)** Para que ca.key no viaje nunca con el proyecto, ni a Git ni a un zip.
- **C)** Porque OpenSSL solo puede escribir ficheros en el directorio personal.
- **D)** Porque los clientes solo confían en las CA guardadas en ~/pki.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Para que ca.key no viaje nunca con el proyecto, ni a Git ni a un zip.

Recuadro «La clave de la CA no viaja».

*Fuente: P2.4 Enunciado · apartado 1*

</details>

#### 222. En `~/pki` tienes `ca.key`, `ca.crt`, `ana.dpl.test.key`, `ana.dpl.test.csr` y `ana.dpl.test.crt`. ¿Qué copias a la carpeta `certs/` que se monta en Nginx?

- **A)** ca.key, ca.crt y ana.dpl.test.csr.
- **B)** ana.dpl.test.crt, ana.dpl.test.key y ca.crt.
- **C)** ana.dpl.test.csr, san.ext y ca.key.
- **D)** Solo ana.dpl.test.crt; la clave la genera Nginx.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** ana.dpl.test.crt, ana.dpl.test.key y ca.crt.

«ca.crt sí; ca.key nunca».

*Fuente: P2.4 Enunciado · apartado 4*

</details>

#### 223. En la práctica de firma digital usaste un certificado autofirmado. Ahora el certificado del servidor lo firma una CA propia del laboratorio. ¿Qué diferencia hay?

- **A)** El nuevo lo firma tu CA, instalada en los clientes; el otro se firma a sí mismo.
- **B)** El autofirmado lleva los nombres en el SAN y el nuevo solo en el campo CN.
- **C)** El nuevo lo firma Let's Encrypt de forma gratuita y el autofirmado, la FNMT.
- **D)** Ninguna: los dos son autofirmados, pero el nuevo usa SHA-256 en vez de SHA-1.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** El nuevo lo firma tu CA, instalada en los clientes; el otro se firma a sí mismo.

Es la pregunta R2.

*Fuente: P2.4 Enunciado · apartado 4 (R2)*

</details>

#### 224. Añades al servicio web de compose.yaml el puerto `"443:443"` y los montajes de `certs/` y `snippets/`. ¿Qué orden aplicas?

- **A)** `docker compose up -d`, que recrea web.
- **B)** `docker compose restart web`, sin recrearlo.
- **C)** `docker compose exec web nginx -s reload`.
- **D)** `docker compose build web`, que lo reconstruye.

<details><summary>Ver respuesta</summary>

**Respuesta: A)** `docker compose up -d`, que recrea web.

Recargar no es reiniciar.

*Fuente: P2.4 Enunciado · apartado 5*

</details>

#### 225. Activas HTTPS solo con `ssl_certificate` y `ssl_certificate_key` y mides con `nmap --script ssl-enum-ciphers`. Después incluyes un snippet con el perfil intermedio de Mozilla y repites. ¿Qué cambia?

- **A)** Aparecen TLS 1.0 y TLS 1.1, que antes estaban desactivados por defecto.
- **B)** Quedan pocos cifrados ECDHE con GCM o CHACHA20 y desaparecen los TLS_RSA_.
- **C)** Se añaden más cifrados TLS_RSA_ para mejorar la compatibilidad con clientes.
- **D)** No cambia nada, porque nmap solo mide la versión de TLS que se negocia.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Quedan pocos cifrados ECDHE con GCM o CHACHA20 y desaparecen los TLS_RSA_.

Antes había más de 20 en TLS 1.2; después, el perfil intermedio.

*Fuente: P2.4 Enunciado · apartado 5 · Teoría apartado 8*

</details>

#### 226. Al poner `include snippets/tls.conf;` dentro de un location, Nginx da `unknown directive "ssl_certificate"`. ¿Por qué?

- **A)** El certificado no está montado dentro del contenedor web.
- **B)** Falta cargar el módulo ssl con load_module en nginx.conf.
- **C)** El snippet tiene que llamarse ssl.conf para que funcione.
- **D)** tls.conf solo va en el contexto server, no en un location.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** tls.conf solo va en el contexto server, no en un location.

Tabla «Si algo no sale».

*Fuente: P2.4 Enunciado · apartado 11*

</details>

#### 227. ¿Por qué la redirección HTTP→HTTPS es un server aparte con `listen 80 default_server` y `server_name _`?

- **A)** Nginx no permite return dentro de un server que escucha en el 443.
- **B)** Así el 301 se convierte en un 302 temporal más seguro.
- **C)** server_name _ es obligatorio para poder usar return 301.
- **D)** Atiende cualquier nombre por HTTP y así no se olvida ningún sitio.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Atiende cualquier nombre por HTTP y así no se olvida ningún sitio.

Es la segunda parte de R3.

*Fuente: P2.4 Enunciado · apartado 5 (R3) · Teoría apartado 7*

</details>

#### 228. Todo el HTTP lo atiende `server { listen 80 default_server; server_name _; return 301 https://$host$request_uri; }`. Alguien pide `http://php.ana.dpl.test/subir.php`. ¿Qué pasa primero?

- **A)** El navegador recibe el formulario sin cifrar junto con un aviso.
- **B)** El sitio PHP ejecuta subir.php por HTTP y luego redirige a HTTPS.
- **C)** Nginx devuelve 400, porque en el puerto 80 ya no queda ningún sitio.
- **D)** Ese server responde 301 a https://php.ana.dpl.test/subir.php.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Ese server responde 301 a https://php.ana.dpl.test/subir.php.

Después: saludo TLS con SNI, certificado comodín y el PHP ya por HTTPS.

*Fuente: P2.4 Enunciado · apartado 5 (validación)*

</details>

#### 229. Pasas los tres sitios a HTTPS y añades un server en el 80 que redirige todo con 301. Ahora aparece un bucle de redirecciones. ¿Qué revisas?

- **A)** Que la cabecera HSTS tenga max-age=300 y no un valor más alto.
- **B)** Que no quede un listen 80 en un sitio ni redirecciones a http://.
- **C)** Que stub_status escuche en 127.0.0.1 y no en todas las interfaces.
- **D)** Que el certificado tenga los dos nombres en el campo SAN del sitio.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Que no quede un listen 80 en un sitio ni redirecciones a http://.

Compruébalo con curl -sI.

*Fuente: P2.4 Enunciado · apartado 11*

</details>

#### 230. Lanzas desde la propia VM un script que hace decenas de peticiones a tus sitios. En el log, la IP de origen de todas es 172.18.0.1. ¿Por qué?

- **A)** El script usa un proxy interno que sustituye la IP de origen.
- **B)** Las peticiones salen de la VM y entran por la puerta de enlace de Docker.
- **C)** trafico.sh falsifica la IP de origen para simular un robot externo.
- **D)** El formato dpl no registra la IP real del cliente, solo la de Docker.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Las peticiones salen de la VM y entran por la puerta de enlace de Docker.

Desde el anfitrión verías la suya.

*Fuente: P2.4 Enunciado · apartado 6*

</details>

#### 231. Generas un informe HTML de GoAccess y lo sirves en /informes/ de un sitio que envía `Content-Security-Policy: default-src 'self'`. Al abrirlo solo se ve la palabra «Dashboard». ¿Qué pasa?

- **A)** El navegador no confía en la CA y bloquea el contenido de la página.
- **B)** Falta el módulo image_filter, que es el que dibuja las gráficas.
- **C)** La CSP bloquea el JavaScript y el CSS que el informe lleva dentro del HTML.
- **D)** GoAccess no ha sabido leer el formato dpl y el informe ha salido vacío.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** La CSP bloquea el JavaScript y el CSS que el informe lleva dentro del HTML.

En la consola (F12) se ve qué directiva falta.

*Fuente: P2.4 Enunciado · apartado 6*

</details>

#### 232. Para que el informe se vea, añades una `add_header` con una CSP relajada dentro de `location ^~ /informes/`. Ahora `curl -sI` de esa zona ya no muestra HSTS ni X-Frame-Options. ¿Qué haces?

- **A)** Añadir always a la CSP para que no anule las demás cabeceras.
- **B)** Poner las cabeceras en nginx.conf, que siempre se heredan a todo.
- **C)** `include snippets/seguridad.conf;` en ese mismo bloque y recargar.
- **D)** Quitar la CSP relajada y abrir el informe directamente por HTTP.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** `include snippets/seguridad.conf;` en ese mismo bloque y recargar.

Es la trampa de add_header.

*Fuente: P2.4 Enunciado · apartado 6*

</details>

#### 233. Solo en `location ^~ /informes/`, protegido con contraseña, la CSP permite `'unsafe-inline'` para que funcione el informe de GoAccess. ¿Por qué se considera aceptable?

- **A)** Porque 'unsafe-inline' no supone ningún riesgo real para el navegador.
- **B)** Porque la CSP no se aplica en las zonas protegidas con auth_basic.
- **C)** Solo afecta al bloque del informe, que además está protegido con contraseña.
- **D)** Porque GoAccess cifra su propio JavaScript y no se puede modificar.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Solo afecta al bloque del informe, que además está protegido con contraseña.

Se relaja solo donde hace falta, no en todo el sitio.

*Fuente: P2.4 Enunciado · apartado 6 (validación)*

</details>

#### 234. Construyes una imagen propia de Nginx que copia conf.d, snippets y sites. Ejecutas `docker run --rm --entrypoint ls p24-ana-web:1.0 /etc/nginx/ssl` y sale «No such file or directory». ¿Está bien?

- **A)** No: falta un `COPY certs/ /etc/nginx/ssl/` en el Dockerfile de la imagen.
- **B)** Sí: los certificados no entran en la imagen; se montan con compose.yaml.
- **C)** No: el .dockerignore está mal escrito y ha borrado la carpeta de la imagen.
- **D)** Sí, pero solo porque la imagen todavía no se ha arrancado nunca con Compose.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** Sí: los certificados no entran en la imagen; se montan con compose.yaml.

Lo que no va dentro, se monta.

*Fuente: P2.4 Enunciado · apartado 7*

</details>

#### 235. Tu servicio web usa ya una imagen propia que copia `sites/` con COPY en lugar de montarla. Cambias una palabra de index.html en la VM y recargas Nginx. ¿Se ve el cambio?

- **A)** Sí: la recarga relee los ficheros que hay en el montaje ./sites.
- **B)** No: sites/ va en la imagen; hay que hacer `docker compose up -d --build`.
- **C)** Sí, pero solo después de 30 s, cuando pasa el siguiente HEALTHCHECK.
- **D)** No: hay que vaciar la carpeta logs/ para que Nginx note el cambio.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** No: sites/ va en la imagen; hay que hacer `docker compose up -d --build`.

Inconveniente de la imagen propia para el día a día.

*Fuente: P2.4 Enunciado · apartado 7 (R5)*

</details>

#### 236. Construyes una imagen propia de Nginx que copia conf.d, snippets y sites. ¿Qué se sigue montando desde compose.yaml en el servicio web?

- **A)** ./certs, ./sites y ./nginx/conf.d.
- **B)** Ninguno: todo va dentro de la imagen.
- **C)** ./nginx/conf.d, ./nginx/snippets y ./sites.
- **D)** ./certs, ./nginx/auth y ./logs.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** ./certs, ./nginx/auth y ./logs.

Son secretos, cambian en cada servidor o los escribe Nginx.

*Fuente: P2.4 Enunciado · apartado 7*

</details>

#### 237. Tu imagen propia de Nginx tiene `HEALTHCHECK … CMD wget -qO- http://127.0.0.1:8080/nginx_status || exit 1`. El servicio web aparece como (unhealthy). ¿Cuál es la causa probable?

- **A)** El .gitignore incluye certs/ y la imagen no encuentra la clave.
- **B)** status.conf no está en la imagen o no escucha en 127.0.0.1:8080.
- **C)** Falta el montaje de ./logs y Nginx no puede escribir sus registros.
- **D)** El certificado del servidor ha caducado y el saludo TLS falla.

<details><summary>Ver respuesta</summary>

**Respuesta: B)** status.conf no está en la imagen o no escucha en 127.0.0.1:8080.

Se investiga con `docker inspect --format '{{json .State.Health}}' p24-ana-web-1`.

*Fuente: P2.4 Enunciado · apartado 11*

</details>

#### 238. En un fichero .gitignore, ¿por qué los comentarios deben ir en su propia línea y no al final de una regla?

- **A)** Git solo lee la primera palabra de cada línea del .gitignore.
- **B)** Así Git ignora también los ficheros cuyo nombre empieza por #.
- **C)** Git no admite ningún comentario dentro del fichero .gitignore.
- **D)** Un # en mitad de una línea no es comentario: forma parte del patrón.

<details><summary>Ver respuesta</summary>

**Respuesta: D)** Un # en mitad de una línea no es comentario: forma parte del patrón.

«Una regla por línea; los comentarios, en su propia línea, empezando por #».

*Fuente: P2.4 Teoría · apartado 14 · Enunciado apartado 7*

</details>

#### 239. ¿Qué ventaja y qué inconveniente tiene desplegar Nginx con una imagen propia (configuración y sitios dentro) frente a la imagen oficial con montajes?

- **A)** Ventaja: los certificados viajan dentro. Inconveniente: la imagen ocupa más espacio.
- **B)** Ventaja: no hace falta Docker en el destino. Inconveniente: no admite HTTPS.
- **C)** Ventaja: el destino solo descarga y arranca. Inconveniente: cada cambio exige reconstruir.
- **D)** Ventaja: se edita en caliente. Inconveniente: no se puede publicar en un registro.

<details><summary>Ver respuesta</summary>

**Respuesta: C)** Ventaja: el destino solo descarga y arranca. Inconveniente: cada cambio exige reconstruir.

Para probar, el montaje; para desplegar, la imagen.

*Fuente: P2.4 Enunciado · apartado 7 (validación)*

</details>
