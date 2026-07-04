# Instalación de Finanplanen

Esta guía describe el proceso de instalación de **Finanplanen** en entornos de desarrollo y producción sobre VPS Linux.

El sistema está diseñado para ejecutarse con Django + MySQL + Redis + Celery, bajo configuración basada en variables de entorno (`.env`).

---

# Requisitos del sistema

## Infraestructura base

- Linux (VPS recomendado: Ubuntu)
- Python 3.10+
- MySQL 8.x
- Redis (última versión estable)
- Git

## Servicios de producción

- Gunicorn (servidor WSGI)
- Nginx (reverse proxy recomendado)
- systemd (gestión de servicios)
- Celery worker + Celery beat

---

# Clonación del proyecto

```bash
git clone https://github.com/Code-Castor28/finanplanen.git
cd finanplanen
```

---

# Creación del entorno virtual

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# Instalación de dependencias

```bash
pip install -r requirements.txt
```

---

# Configuración de variables de entorno

Crear archivo `.env` basado en `.env.example`:

```bash
cp .env.example .env
```

Editar valores:

```env
DEBUG=False
SECRET_KEY=tu_clave_segura

DB_NAME=finanplanen
DB_USER=root
DB_PASSWORD=tu_password
DB_HOST=127.0.0.1
DB_PORT=3306

ALLOWED_HOSTS=tu-dominio.com
```

---

# Configuración de base de datos (MySQL 8)

```bash
mysql -u root -p
```

```sql
CREATE DATABASE finanplanen CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

# Migraciones

```bash
python manage.py migrate
```

---

# Crear superusuario

```bash
python manage.py createsuperuser
```

---

# Ejecutar en entorno de desarrollo

```bash
python manage.py runserver
```

El proyecto estará disponible en:
```
http://127.0.0.1:8000
```

---

# Despliegue en producción (VPS Linux)

## 1. Gunicorn

Instalar:

```bash
pip install gunicorn
```

Ejecutar manual:

```bash
gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

---

## 2. systemd service (recomendado)

Ejemplo:

```ini
[Unit]
Description=Finanplanen Django App
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/finanplanen
ExecStart=/home/ubuntu/finanplanen/venv/bin/gunicorn config.wsgi:application --bind 127.0.0.1:8000

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## 3. Redis (servicio requerido)

```bash
sudo systemctl enable redis
sudo systemctl start redis
```

---

## 4. Celery Worker

```bash
celery -A config worker -l info
```

---

## 5. Celery Beat (tareas programadas)

```bash
celery -A config beat -l info
```

---

# Arquitectura de ejecución

```
[ Usuario ]
     ↓
[ Nginx ]
     ↓
[ Gunicorn ]
     ↓
[ Django ]
 ├── MySQL
 ├── Redis
 ├── Celery Worker
 └── Celery Beat
```

---

# Notas importantes

- Celery worker y beat deben ejecutarse en procesos separados.
- Redis es obligatorio para colas de tareas.
- MySQL debe usar UTF8MB4 para evitar problemas de caracteres.
- `DEBUG=False` en producción es obligatorio.
- Gunicorn nunca debe exponerse directamente a internet (usar Nginx).

---

# Errores comunes

- Olvidar activar el entorno virtual.
- No configurar `ALLOWED_HOSTS`.
- Ejecutar Celery sin Redis activo.
- No separar worker y beat.
- Usar `runserver` en producción (grave error).

---

# Recomendación final

Este sistema está diseñado para escalar en VPS. La separación de servicios (Django, Redis, Celery, MySQL) no es opcional: es la base de su estabilidad.

En producción, cada componente debe ser tratado como un servicio independiente.