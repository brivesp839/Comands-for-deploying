# Guía Maestra de Despliegue y CI/CD (Chuleta de Examen)

Todo lo que hemos hecho en las prácticas reunido en un solo sitio, en **texto claro**, ordenado paso a paso, con **capturas** y **todos los comandos** listos para copiar y pegar en el examen.

---

## Mapa General: ¿Qué hemos hecho en todas las carpetas? (Con enlaces)

| Práctica / Carpeta | Qué hace | Ir a la sección |
| :--- | :--- | :--- |
| **Pizarra (Base AWS)** | Crear instancia EC2 (`t2.medium`, Ubuntu, 30GB, `vockey`, puertos `22/80/443`), IP Elástica, No-IP, VS Code Remote-SSH, clonar repo y `main.sh` | [Parte 1: Los 7 pasos base](#parte-1-los-7-pasos-base-en-aws-ec2) |
| **`SSH-Despliegue` (1.1)** | Conexión SSH + instalación básica de LAMP (Apache, PHP, MySQL) y `phpinfo()` | [Resumen 1.1](#11-ssh-y-pila-lamp-básica-ssh-despliegue) |
| **`despliegue1.2` (1.2)** | Despliegue de app PHP + MySQL con `.env`, `install_lamp.sh` y `deploy.sh` | [Resumen 1.2](#12-app-web-php--mysql-con-env-despliegue12) |
| **`DesplieguePractica1.4-daw` (1.4)** | Certificado SSL **autofirmado** con `openssl` y redirección HTTP → HTTPS en Apache | [Resumen 1.4](#14-certificado-ssl-autofirmado-con-openssl-desplieguepractica14-daw) |
| **`DespliegueEjercicio1DAW2` / `Cerbot` (1.5)** | Certificado SSL **real** con **Certbot (Let's Encrypt)** + `virtualhost.conf.template` + `envsubst` | [Resumen 1.5](#15-certificado-ssl-real-con-certbot-y-plantillas-despliegueejercicio1daw2) |
| **`Despliegue1.6` (1.6)** | Despliegue completo automático con `main.sh`: LAMP + Certbot + **WordPress (WP-CLI)** + `.htaccess` + **WPS Hide Login** | [Paso 7 (main.sh)](#paso-7-ejecutar-el-script-mainsh-en-la-instancia) |
| **`prestashop`** | **PrestaShop + MySQL + phpMyAdmin + `https-portal`** con **Docker Compose** | [Resumen PrestaShop](#prestashop-con-docker-compose-y-https-portal-prestashop) |
| **`Despliegue3.2` (3.2)** | **WordPress + MariaDB + phpMyAdmin + `https-portal`** con Docker Compose, **`docker login dhi.io`** y `STAGE: staging → production` | [Resumen 3.2](#wordpress-con-docker-dhiio-y-https-portal-despliegue32) |
| **`Despliegue3.4` (3.4 - CI/CD)** | **Dockerfile + Docker Hub + GitHub Actions**: subir cambios desde **VS Code** (`git push`) para construir y publicar la imagen automáticamente, y desplegar en EC2 | [Parte 3: Subir a Docker Hub y CI/CD desde VS Code](#parte-3-subir-a-docker-hub-y-automatizar-desde-vs-code-cicd) |
| **Todos los comandos** | Chuleta rápida agrupada (Git, SSH, Apache, MySQL, Certbot, Docker, Docker Hub) | [Parte 4: Todos los comandos reunidos](#parte-4-todos-los-comandos-reunidos) |

---

## Parte 1: Los 7 pasos base en AWS EC2

![Esquema de pasos en la pizarra](images/00-pizarra-pasos.jpg)

### Paso 1: Crear la instancia en AWS EC2

Entra en **EC2 → Lanzar instancia**:
- **Imagen (AMI):** **Ubuntu Server** (22.04 o 24.04 LTS).
- **Tipo de instancia:** `t2.medium` (o `t3.medium`).
- **Par de claves:** `vockey` (archivo `vockey.pem`).
- **Almacenamiento:** **30 GB**.
- **Grupo de seguridad (reglas de entrada):**
  - **22 (SSH)** → terminal y VS Code.
  - **80 (HTTP)** → web y validación de Certbot / `https-portal`.
  - **443 (HTTPS)** → web segura con SSL.
  - *(Opcional si usas phpMyAdmin en Docker)*: **8080 (TCP)**.

![Grupo de seguridad en AWS](images/02-aws-security-group.jpg)

---

### Paso 2 y 3: Crear IP Elástica y asignarla a la instancia

1. En EC2 → menú izquierdo **Red y seguridad → Direcciones IP elásticas**.
2. **Asignar dirección IP elástica** → **Asignar**.
3. Selecciona la IP → **Acciones → Asociar dirección IP elástica** → elige tu instancia → **Asociar**.

![Instancia EC2 e IP elástica asignada](images/01-aws-instancia-ip.jpg)

---

### Paso 4: Registrar dominio en No-IP y asociarlo a la IP Elástica

1. Entra en [No-IP](https://www.noip.com/) → **Dynamic DNS → No-IP Hostnames → Create Hostname**.
2. Escribe tu dominio (ej. `mi-examen.ddns.net`) y en **IPv4 Address** pega tu **IP Elástica**.
3. Comprueba desde tu PC que resuelve:

```bash
ping mi-examen.ddns.net
```

![Configuración del dominio en No-IP](images/03-noip-dns.png)

---

### Paso 5: Configurar VS Code para conectar con la nueva instancia

1. En Windows abre `C:\Users\Usuario\.ssh\config` (o en VS Code: `Ctrl + Shift + P` → `Remote-SSH: Open SSH Configuration File`) y actualiza la IP:

```sshconfig
Host examen-aws
    HostName TU_IP_ELASTICA
    User ubuntu
    IdentityFile "C:\Users\Usuario\Documents\DAW\DAW2\DespliegueWeb\vockey.pem"
```

2. En VS Code pulsa `Ctrl + Shift + P` → **`Remote-SSH: Connect to Host...`** → elige **`examen-aws`** → **Linux** → **Continue**.
3. *(Desde terminal directo en Windows)*:

```powershell
ssh -i "C:\Users\Usuario\Documents\DAW\DAW2\DespliegueWeb\vockey.pem" ubuntu@TU_IP_ELASTICA
```

---

### Paso 6: Clonar el repositorio en la instancia y configurar `.env`

Dentro de la instancia (en el terminal de VS Code), clona el repo que necesites usando **HTTPS** (no pide clave SSH):

```bash
cd ~
git clone https://github.com/antonioluisnavarrogrima-blip/Despliegue1.6.git
```

*(Otros repos tuyos disponibles para clonar por HTTPS)*:
```bash
git clone https://github.com/antonioluisnavarrogrima-blip/SSH-Despliegue.git
git clone https://github.com/antonioluisnavarrogrima-blip/despliegue1.2.git
git clone https://github.com/antonioluisnavarrogrima-blip/DesplieguePractica1.4-daw.git
git clone https://github.com/antonioluisnavarrogrima-blip/DespliegueEjercicio1DAW2.git
git clone https://github.com/antonioluisnavarrogrima-blip/prestashop.git
git clone https://github.com/antonioluisnavarrogrima-blip/Despliegue3.2.git
git clone https://github.com/antonioluisnavarrogrima-blip/Despliegue3.4.git
```

Prepara el archivo `.env` a partir de `.env.example`:

```bash
cd ~/Despliegue1.6/scripts
cp .env.example .env
nano .env
```

Rellena tu dominio de No-IP, correo, base de datos y datos de WordPress:

```bash
LETS_ENCRYPT_DOMAIN=tu-dominio.ddns.net
LETS_ENCRYPT_EMAIL=antonioluisnavarrogrima@gmail.com

DB_NAME=wordpress_db
DB_USER=wordpress_user
DB_PASSWORD=tu_password_seguro
DB_HOST=localhost
IP_CLIENTE_MYSQL=localhost

WORDPRESS_TITLE="Mi Sitio WordPress"
WORDPRESS_ADMIN_USER=admin
WORDPRESS_ADMIN_PASSWORD=admin_password_seguro
WORDPRESS_ADMIN_EMAIL=antonioluisnavarrogrima@gmail.com

URL_HIDE_LOGIN=mi-login-secreto
```

*(Guardar en `nano`: `Ctrl + O`, `Enter`. Salir: `Ctrl + X`)*

![Configuración del archivo .env](images/04-env-variables.png)

---

### Paso 7: Ejecutar el script `main.sh` en la instancia

```bash
cd ~/Despliegue1.6/scripts
chmod +x *.sh
sudo ./main.sh
```

`main.sh` ejecuta automáticamente en orden:
1. `./install_lamp.sh` → instala Apache, PHP, MySQL y activa `mod_rewrite`.
2. `./setup_letsencrypt_certificate.sh` → instala Certbot, rellena `virtualhost.conf.template` con `envsubst` y pide el SSL con redirección a HTTPS.
3. `./deploy_wordpress.sh` → descarga WP-CLI y WordPress, crea la BD, instala WordPress, genera el `.htaccess` y oculta el login con `wps-hide-login`.

![Ejecución de main.sh en la terminal](images/05-ejecucion-main.jpg)

Comprueba en el navegador `https://tu-dominio.ddns.net` y `https://tu-dominio.ddns.net/mi-login-secreto`:

![WordPress instalado con HTTPS](images/06-wordpress-https.png)

![Login personalizado con WPS Hide Login](images/07-login-oculto.png)

---

## Parte 2: Qué se hace en cada una de tus prácticas

### 1.1. SSH y Pila LAMP básica (`SSH-Despliegue`)
- Conectar por SSH a EC2 y automatizar `install_lamp.sh` (`apt update`, `apache2`, `php`, `libapache2-mod-php`, `php-mysql`, `a2enmod rewrite`, `mysql-server`, copiar `000-default.conf` con `DirectoryIndex index.php index.html` y `AllowOverride All`, y `chown -R www-data:www-data /var/www/html`).

### 1.2. App web PHP + MySQL con `.env` (`despliegue1.2`)
- Igual que 1.1 pero añade `scripts/deploy.sh`: clona la app PHP en `/tmp`, la copia a `/var/www/html`, crea BD y usuario en MySQL leyendo `.env`, importa el `.sql` y actualiza `config.php`.
- **Importante:** ejecutar siempre desde dentro de `scripts/` (`cd scripts && sudo ./install_lamp.sh && sudo ./deploy.sh`).

### 1.4. Certificado SSL autofirmado con OpenSSL (`DesplieguePractica1.4-daw`)
- Si piden HTTPS **sin dominio / sin Let's Encrypt**, se genera un certificado autofirmado con `openssl` leyendo `OPENSSL_*` del `.env` y activando `default-ssl.conf` + módulo `ssl` (`sudo a2enmod ssl && sudo a2ensite default-ssl.conf`).

### 1.5. Certificado SSL real con Certbot y plantillas (`DespliegueEjercicio1DAW2`)
- Sustituye OpenSSL por **Certbot** (`snap install --classic certbot`) y usa `envsubst` sobre `conf/virtualhost.conf.template` para generar el VirtualHost con `LETS_ENCRYPT_DOMAIN` y `LETS_ENCRYPT_EMAIL`, y luego:
  ```bash
  certbot --apache -m "$LETS_ENCRYPT_EMAIL" --agree-tos --no-eff-email -d "$LETS_ENCRYPT_DOMAIN" --non-interactive --redirect
  ```

### PrestaShop con Docker Compose y `https-portal` (`prestashop`)
- 4 contenedores en `compose.yaml`: `mysql`, `phpmyadmin` (puerto `8080`), `prestashop` y `https-portal` (puertos `80` y `443`, que pide el certificado Let's Encrypt automáticamente para `${DOMAIN}`).
- Para levantarlo:
  ```bash
  cd ~/prestashop
  cp .env.example .env && nano .env
  docker compose up -d
  docker compose ps
  ```

### WordPress con Docker, `dhi.io` y `https-portal` (`Despliegue3.2`)
- Igual que PrestaShop pero usando imágenes endurecidas de **`dhi.io`** (Docker Hardened Images), por lo que **antes de `docker compose up -d`** hay que iniciar sesión:
  ```bash
  docker login dhi.io
  ```
- **Truco importante de examen:** en `compose.yaml`, `https-portal` tiene `STAGE: 'staging'` para hacer pruebas sin gastar el límite semanal de Let's Encrypt. Cuando ya funciona, se cambia a `STAGE: 'production'` y se recrea solo ese servicio:
  ```bash
  docker compose up -d https-portal
  ```

---

## Parte 3: Subir a Docker Hub y Automatizar desde VS Code (CI/CD)

Aquí tienes las **dos formas** de subir imágenes a Docker Hub y cómo automatizar todo desde **VS Code → GitHub Actions → Docker Hub → AWS EC2**.

### Opción A: Subir una imagen a Docker Hub manualmente (desde terminal)

```bash
# 1. Iniciar sesión en Docker Hub (pide usuario y contraseña/token)
docker login

# 2. Construir la imagen desde la carpeta donde está el Dockerfile
docker build -t tu_usuario/nombre_imagen:1.0 .

# 3. (Opcional) Etiquetar también como latest
docker tag tu_usuario/nombre_imagen:1.0 tu_usuario/nombre_imagen:latest

# 4. Subir la imagen a Docker Hub
docker push tu_usuario/nombre_imagen:1.0
docker push tu_usuario/nombre_imagen:latest
```

---

### Opción B: Automatizar la subida desde VS Code con GitHub Actions (CI/CD - `Despliegue3.4`)

#### Paso 1: Crear el Token de Acceso en Docker Hub

1. En [Docker Hub](https://hub.docker.com/) → clic en tu **avatar (arriba a la derecha) → Account settings**:

![Account settings en Docker Hub](images/08-dockerhub-settings.png)

2. Menú izquierdo → **Personal access tokens** → **Generate new token**:

![Personal access tokens en Docker Hub](images/09-dockerhub-tokens.png)

3. Pon nombre (ej. `github-actions`), permisos **Read & Write**, pulsa **Generate** y **copia el token**:

![Crear token en Docker Hub](images/10-dockerhub-create-token.png)

#### Paso 2: Guardar los Secrets en GitHub

1. En tu repositorio de GitHub → **Settings → Secrets and variables → Actions**:

![Secrets and variables en GitHub](images/11-github-secrets-menu.png)

2. Pulsa **New repository secret** y crea estos dos:
   - `DOCKERHUB_USERNAME` → tu usuario de Docker Hub.
   - `DOCKERHUB_TOKEN` → el token copiado de Docker Hub.

![Secrets añadidos en GitHub](images/12-github-secrets-added.png)

#### Paso 3: Crear los archivos en tu proyecto desde VS Code

1. **`Dockerfile`**:
```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y nginx git && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN rm -rf /var/www/html/* && \
    git clone https://github.com/josejuansanchez/2048.git /var/www/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

2. **`compose.yaml`**:
```yaml
services:
  web:
    image: tu_usuario_dockerhub/2048:1.0
    ports:
      - 80:80
    restart: always
```

3. **`.github/workflows/docker.yml`**:
```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/2048:1.0
            ${{ secrets.DOCKERHUB_USERNAME }}/2048:latest
```

#### Paso 4: Iniciar sesión en Git desde VS Code y hacer `git push`

Si en el PC o en VS Code aún no tienes configurado Git:

```bash
git config --global user.name "Antonio Luis"
git config --global user.email "antonioluisnavarrogrima@gmail.com"
```

Al hacer `git push` desde el terminal integrado de VS Code (`Ctrl + ñ`) o desde la pestaña **Control de código fuente** de VS Code, se abrirá el navegador para iniciar sesión en GitHub (Credential Manager) y al subir los cambios a `main` se lanzará GitHub Actions solo:

```bash
git add .
git commit -m "Dockerfile, compose.yaml y GitHub Actions"
git push
```

![Push a GitHub para lanzar GitHub Actions](images/13-git-push.png)

#### Paso 5: Desplegar en AWS EC2 con Docker Compose

```bash
# Liberar el puerto 80 si había otro proyecto o Apache corriendo
cd ~/otra-practica && docker compose down
sudo systemctl stop apache2

# Descargar la imagen recién subida a Docker Hub y levantar
cd ~/Despliegue3.4
docker compose pull
docker compose up -d
docker compose ps
```

![Contenedor levantado con docker compose ps](images/14-docker-compose-ps.png)

Abre `http://TU_IP_ELASTICA` (o tu dominio) y comprueba:

![Aplicación funcionando en el navegador](images/15-2048-funcionando.png)

---

## Parte 4: Todos los comandos reunidos

### Git y VS Code

```bash
git config --list --show-origin                        # Ver configuración actual de Git
git config --global user.name "Antonio Luis"           # Configurar nombre
git config --global user.email "antonioluisnavarrogrima@gmail.com" # Configurar email
git clone https://github.com/usuario/repo.git          # Clonar por HTTPS (sin clave SSH)
git status                                             # Ver cambios pendientes
git add .                                              # Preparar todos los archivos
git commit -m "Mensaje"                                # Hacer commit
git push                                               # Subir a GitHub (dispara CI/CD)
git pull                                               # Traer últimos cambios en la instancia
```

### SSH y VS Code Remote-SSH

```powershell
# Conectar por terminal desde Windows con vockey.pem
ssh -i "C:\Users\Usuario\Documents\DAW\DAW2\DespliegueWeb\vockey.pem" ubuntu@TU_IP_ELASTICA
```
```bash
# Si estás en Linux/Mac y da error de permisos en la clave .pem:
chmod 400 vockey.pem
```

### Sistema, scripts y permisos en Ubuntu

```bash
sudo apt update && sudo apt upgrade -y                 # Actualizar paquetes
cp .env.example .env && nano .env                      # Crear y editar variables de entorno
chmod +x *.sh                                          # Dar permisos de ejecución a scripts
sudo ./main.sh                                         # Ejecutar script principal
sudo chown -R www-data:www-data /var/www/html          # Permisos web para Apache
sudo chmod -R 755 /var/www/html                        # Permisos de lectura/ejecución
```

### Apache y SSL (OpenSSL / Certbot)

```bash
sudo systemctl status apache2                          # Ver estado de Apache
sudo systemctl restart apache2                         # Reiniciar Apache
sudo systemctl stop apache2                            # Parar Apache (para liberar puerto 80 para Docker)
sudo apache2ctl -t                                     # Comprobar sintaxis de VirtualHosts
sudo a2ensite archivo.conf                             # Activar sitio
sudo a2dissite 000-default.conf                        # Desactivar sitio por defecto
sudo a2enmod rewrite                                   # Activar .htaccess
sudo a2enmod ssl                                       # Activar módulo SSL (autofirmado)
sudo tail -n 50 /var/log/apache2/error.log             # Ver últimos errores de Apache
sudo certbot certificates                              # Ver certificados de Let's Encrypt
sudo certbot renew --dry-run                           # Probar renovación
```

### MySQL / MariaDB

```bash
sudo mysql -u root                                     # Entrar a MySQL como root
```
```sql
SHOW DATABASES;
CREATE DATABASE nombre_bd;
CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON nombre_bd.* TO 'usuario'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Docker, Docker Hub y Docker Compose

```bash
docker login                                           # Iniciar sesión en Docker Hub
docker login dhi.io                                    # Iniciar sesión en Docker Hardened Images (Práctica 3.2)
docker build -t usuario/imagen:1.0 .                   # Construir imagen desde Dockerfile
docker push usuario/imagen:1.0                         # Subir imagen manualmente a Docker Hub
docker compose pull                                    # Descargar última imagen de Docker Hub
docker compose up -d                                   # Levantar contenedores en segundo plano
docker compose up -d https-portal                      # Recrear solo un servicio (ej. al pasar a production)
docker compose ps                                      # Ver estado de los contenedores
docker compose logs -f                                 # Ver logs en tiempo real
docker compose down                                    # Parar y eliminar contenedores
docker ps -a                                           # Ver todos los contenedores (incluso parados)
```
