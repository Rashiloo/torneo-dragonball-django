# 🐉 Torneo de Artes Marciales — Dragon Ball (Django)

Aplicación web desarrollada en **Python y Django** para la gestión integral de un torneo de artes marciales inspirado en Dragon Ball. Implementa el patrón arquitectónico **MVT (Modelo-Vista-Plantilla)**, autenticación personalizada por correo electrónico, operaciones CRUD completas y validaciones de integridad de datos.

---

## 1. Tecnologías Utilizadas

* **Lenguaje:** Python 3.12
* **Framework Web:** Django 6.1
* **Base de Datos Relacional:** SQLite 3 (`db.sqlite3`)
* **Frontend:** HTML5, CSS3 y Bootstrap 5

---

## 2. Requisitos Previos

* Tener instalado **Python 3.10 o superior** (con `pip` incluido).
* Tener instalado **Git** (opcional, para clonar el repositorio).

---

## 3. Instalación y Configuración

1. **Clonar el repositorio o descomprimir el código fuente:**
   ```bash
   git clone [https://github.com/rashiloo/torneo-dragonball-django.git](https://github.com/rashiloo/torneo-dragonball-django.git)
   cd torneo-dragonball-django
   ```

2. **Crear y activar el entorno virtual:**
   * **En Windows (Git Bash):**
     ```bash
     python -m venv venv
     source venv/Scripts/activate
     ```
   * **En Linux / WSL / macOS:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Instalar las dependencias del proyecto:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Generar y aplicar las migraciones de la base de datos:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

## 4. Ejecución del Sistema

1. **Iniciar el servidor de desarrollo de Django:**
   ```bash
   python manage.py runserver
   ```

2. **Acceder desde el navegador web:**
   * **Vista principal (Tarjetas de Peleadores):** `http://127.0.0.1:8000/`
   * **Registro de Administradores:** `http://127.0.0.1:8000/registro/`
   * **Inicio de Sesión:** `http://127.0.0.1:8000/login/`
   * **Gestión de Duelos:** `http://127.0.0.1:8000/duelos/`
   * **Historial de Resultados:** `http://127.0.0.1:8000/resultados/`

---

## 5. Módulos y Reglas de Negocio Implementadas

* **Módulo 1 (Autenticación y Seguridad):** Registro e inicio de sesión mediante correo electrónico único (`AbstractUser`), cierre de sesión por `POST` y protección de rutas administrativas mediante el decorador `@login_required`.
* **Módulo 2 (Peleadores):** CRUD completo con visualización en tarjetas responsivas, fotografía del personaje, categoría, nivel de experiencia y estado (`Activo` / `Inactivo`).
* **Módulo 3 (Duelos):** Programación y edición de combates entre dos peleadores distintos, con fecha, hora, arena, ronda y estado (`Programado`, `En curso`, `Finalizado`, `Cancelado`).
* **Módulo 4 (Resultados):** Registro único por duelo (relación `OneToOneField`) con validación del lado del servidor para impedir resultados en duelos cancelados y verificar que el ganador pertenezca al enfrentamiento.

---

## 6. Comparativa Breve: Django vs. Laravel

| Aspecto | Django (Python) | Laravel (PHP) |
| :--- | :--- | :--- |
| **Patrón Arquitectónico** | **MVT** (Model - View - Template). | **MVC** (Model - View - Controller). |
| **ORM y Migraciones** | ORM integrado con generación automática de migraciones (`makemigrations` / `migrate`). | **Eloquent ORM** con migraciones escritas manualmente en PHP (`php artisan migrate`). |
| **Autenticación Base** | Sistema nativo (`django.contrib.auth`) extensible mediante `AbstractUser`. | Paquetes oficiales como **Laravel Breeze** o **Jetstream**. |
| **Motor de Plantillas** | **Django Template Language (DTL)** con herencia (`{% extends %}`) y protección CSRF nativa. | **Blade** con directivas (`@extends`, `@csrf`) compiladas a PHP plano. |
| **Panel Administrativo** | Generado automáticamente (`/admin/`) a partir de los modelos registrados. | Requiere instalación de paquetes externos (ej. Filament o Nova). |
