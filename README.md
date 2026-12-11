# Guía Rápida de Despliegue en AWS (Chuleta de Examen)

Guía paso a paso con todo lo necesario para levantar la práctica desde cero en AWS EC2, conectar por VS Code, clonar el repositorio y ejecutar `main.sh` sin perder tiempo en el examen.

![Esquema de pasos en la pizarra](images/00-pizarra-pasos.jpg)

---

## Resumen rápido de los 7 pasos

1. **Crear instancia EC2** en AWS (`t2.medium` / `t3.medium`, Ubuntu, 30 GB, clave `vockey`, puertos `22`, `80` y `443`).
2. **Crear una IP Elástica**.
3. **Asignar la IP Elástica** a la instancia.
4. **Registrar dominio en No-IP** y apuntarlo a esa IP Elástica.
5. **Configurar VS Code (Remote-SSH)** para conectarte a la nueva instancia.
6. **Clonar tu repositorio** en la instancia y rellenar el `.env`.
7. **Ejecutar `main.sh`** dentro de la instancia.

---

## Paso 1: Crear la instancia en AWS EC2

Entra en **EC2 → Lanzar instancia** y configura exactamente esto:

- **Nombre:** el de tu práctica (ej. `examen-despliegue`).
- **Imagen (AMI):** **Ubuntu Server** (22.04 o 24.04 LTS).
- **Tipo de instancia:** `t2.medium` (o `t3.medium` si no está disponible).
- **Par de claves (Key pair):** `vockey` (descarga o usa el archivo `vockey.pem` que ya tienes).
- **Almacenamiento:** **30 GB** (`gp2` o `gp3`).
- **Grupo de seguridad (Firewall):** permite el tráfico entrante en estos 3 puertos:
  - **22 (SSH)** → para conectarte con VS Code / terminal.
  - **80 (HTTP)** → para tráfico web normal y validación de Certbot.
  - **443 (HTTPS)** → para el tráfico seguro con SSL.

![Grupo de seguridad en AWS](images/02-aws-security-group.jpg)

---

## Paso 2 y 3: Crear IP Elástica y asignarla a la instancia

Si apagas y enciendes la instancia, la IP pública cambia. Por eso usamos una **IP Elástica** fija:

1. En el menú izquierdo de EC2 ve a **Red y seguridad → Direcciones IP elásticas**.
2. Pulsa **Asignar dirección IP elástica** → **Asignar**.
3. Selecciona la IP recién creada → **Acciones → Asociar dirección IP elástica**.
4. Elige tu **instancia** en el desplegable y pulsa **Asociar**.

> Apunta esa IP pública fija porque la vas a necesitar en No-IP y en VS Code.

![Instancia EC2 e IP elástica asignada](images/01-aws-instancia-ip.jpg)

---

## Paso 4: Registrar dominio en No-IP y asociarlo a la IP Elástica

1. Entra en [No-IP](https://www.noip.com/) e inicia sesión.
2. Ve a **Dynamic DNS → No-IP Hostnames → Create Hostname**.
3. Pon el **Hostname** que quieras (ej. `mi-examen-daw.ddns.net`).
4. En **IPv4 Address**, pega la **IP Elástica** de tu instancia en AWS.
5. Guarda el registro.

![Configuración del dominio en No-IP](images/03-noip-dns.png)

Comprueba desde tu PC que el dominio ya resuelve a tu IP:

```bash
ping tu-dominio.ddns.net
```

---

## Paso 5: Configurar VS Code para conectar con la nueva instancia

### 5.1. Editar el archivo de configuración SSH

En Windows abre tu archivo `C:\Users\Usuario\.ssh\config` (o desde VS Code: `Ctrl + Shift + P` → `Remote-SSH: Open SSH Configuration File`) y añade o actualiza el host con la **nueva IP Elástica**:

```sshconfig
Host examen-aws
    HostName TU_IP_ELASTICA
    User ubuntu
    IdentityFile "C:\Users\Usuario\Documents\DAW\DAW2\DespliegueWeb\vockey.pem"
```

### 5.2. Conectar desde VS Code

1. Pulsa `Ctrl + Shift + P` (o el botón azul `><` abajo a la izquierda).
2. Selecciona **Remote-SSH: Connect to Host...**.
3. Elige **`examen-aws`**.
4. Si te pregunta por el sistema operativo de la máquina remota, elige **Linux** y acepta la huella (*Continue*).

*(Alternativa rápida desde terminal en Windows)*:

```powershell
ssh -i "C:\Users\Usuario\Documents\DAW\DAW2\DespliegueWeb\vockey.pem" ubuntu@TU_IP_ELASTICA
```

---

## Paso 6: Clonar el repositorio en la instancia y preparar el `.env`

Una vez dentro de la instancia (en el terminal de VS Code), actualiza paquetes si hace falta y clona el repositorio que necesites.

> **Nota:** Usa la URL **HTTPS** si la instancia no tiene clave SSH configurada para GitHub.

```bash
# 1. Ir a tu carpeta personal
cd ~

# 2. Clonar el repo (elige el que corresponda al examen)
git clone https://github.com/antonioluisnavarrogrima-blip/Despliegue1.6.git
# Otros repos disponibles:
# git clone https://github.com/antonioluisnavarrogrima-blip/DespliegueEjercicio1DAW2.git
# git clone https://github.com/antonioluisnavarrogrima-blip/despliegue1.2.git
# git clone https://github.com/antonioluisnavarrogrima-blip/DesplieguePractica1.4-daw.git
# git clone https://github.com/antonioluisnavarrogrima-blip/SSH-Despliegue.git
# git clone https://github.com/antonioluisnavarrogrima-blip/Despliegue3.2.git
# git clone https://github.com/antonioluisnavarrogrima-blip/prestashop.git
```

### Preparar el archivo `.env`

Entra en la carpeta de scripts, copia el `.env.example` a `.env` y rellena tus datos (sobre todo el dominio de No-IP y tu email):

```bash
cd ~/Despliegue1.6/scripts
cp .env.example .env
nano .env
```

Variables típicas que debes revisar en `.env`:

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

*(En `nano`, guarda con `Ctrl + O`, `Enter`, y sal con `Ctrl + X`)*

![Configuración del archivo .env](images/04-env-variables.png)

---

## Paso 7: Ejecutar el script `main.sh` en la instancia

Antes de ejecutarlo, asegúrate de que todos los scripts `.sh` tienen permisos de ejecución y lánzalo con `sudo` desde la carpeta `scripts`:

```bash
cd ~/Despliegue1.6/scripts
chmod +x *.sh
sudo ./main.sh
```

¿Qué hace `main.sh` por debajo?

```bash
#!/bin/bash
set -ex
./install_lamp.sh                  # Instala Apache, PHP y MySQL + mod_rewrite
./setup_letsencrypt_certificate.sh # Instala Certbot, configura VirtualHost y pide SSL
./deploy_wordpress.sh              # Descarga WP-CLI y WordPress, crea BD, .htaccess y oculta login
```

![Ejecución de main.sh en la terminal](images/05-ejecucion-main.jpg)

---

## Comprobación final en el navegador

1. Entra en `https://tu-dominio.ddns.net` y comprueba que carga con el **candado de HTTPS** sin errores:

![WordPress instalado con HTTPS](images/06-wordpress-https.png)

2. Si usaste **WPS Hide Login**, comprueba que `/wp-admin` está bloqueado y el acceso está en `https://tu-dominio.ddns.net/mi-login-secreto`:

![Login personalizado con WPS Hide Login](images/07-login-oculto.png)

---

## Chuleta de comandos útiles para desarrollar y depurar en el examen

### Sistema y permisos

```bash
sudo apt update && sudo apt upgrade -y       # Actualizar repositorios y sistema
chmod +x *.sh                                # Dar permisos de ejecución a scripts
sudo chown -R www-data:www-data /var/www/html # Dar permisos de Apache a la carpeta web
sudo chmod -R 755 /var/www/html              # Permisos estándar de lectura/ejecución
```

### Apache y VirtualHosts

```bash
sudo systemctl status apache2                # Ver si Apache está corriendo
sudo systemctl restart apache2               # Reiniciar Apache tras cambiar un .conf
sudo apache2ctl -t                           # Comprobar errores de sintaxis en Apache
sudo a2ensite archivo.conf                   # Activar un VirtualHost
sudo a2dissite 000-default.conf              # Desactivar el VirtualHost por defecto
sudo a2enmod rewrite                         # Activar mod_rewrite (.htaccess)
sudo tail -n 50 /var/log/apache2/error.log   # Ver los últimos errores de Apache
```

### Certbot (Let's Encrypt)

```bash
sudo certbot certificates                    # Ver certificados instalados y su caducidad
sudo certbot renew --dry-run                 # Probar renovación automática
```

### MySQL / MariaDB

```bash
sudo mysql -u root                           # Entrar a la consola de MySQL como root
```

```sql
SHOW DATABASES;
CREATE DATABASE nombre_bd;
CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON nombre_bd.* TO 'usuario'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Git (en tu PC o en la instancia)

```bash
git status                                   # Ver archivos modificados
git add .                                    # Añadir todos los cambios
git commit -m "Mensaje del cambio"           # Guardar commit
git push                                     # Subir cambios a GitHub
git pull                                     # Traer últimos cambios en la instancia
```

### Docker Compose (por si cae práctica de contenedores)

```bash
docker compose up -d                         # Levantar contenedores en segundo plano
docker compose ps                            # Ver estado de los contenedores
docker compose logs -f                       # Ver logs en tiempo real
docker compose down                          # Parar y eliminar contenedores
```
