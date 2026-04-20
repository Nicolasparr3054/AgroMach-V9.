# 🌱 AgroMatch — Plataforma de Empleos Agrícolas

> Conectamos agricultores con trabajadores del campo de forma rápida, segura y moderna.

---

## 📋 Descripción

**AgroMatch** es una plataforma web diseñada para facilitar la contratación de trabajadores agrícolas en Colombia. Permite a los agricultores publicar ofertas de trabajo y a los trabajadores postularse, gestionar su historial laboral y recibir recomendaciones personalizadas, todo desde un mismo lugar.

---

## 🚀 Tecnologías utilizadas

| Capa | Tecnología |
|------|-----------|
| Backend | Python · Flask |
| Base de datos | MySQL (`Agromach_V2`) |
| Frontend | HTML5 · CSS3 · JavaScript |
| Autenticación | Flask Session · bcrypt · OAuth (Google / Facebook) |
| Email | Flask-Mail · smtplib |
| Archivos | Werkzeug (subida de imágenes y documentos) |

---

## 📁 Estructura del proyecto

```
AgroMach/
├── conexion/
│   ├── app.py              # Servidor Flask principal (rutas y lógica)
│   ├── conexion.py         # Módulo de conexión a MySQL
│   └── crear_admin.py      # Script para crear usuario administrador
├── vista/
│   ├── inicio-sesion.html
│   ├── seleccion-rol.html
│   ├── registro-agricultor.html
│   ├── registro-trabajador.html
│   ├── index-agricultor.html
│   ├── index-trabajador.html
│   ├── index-administrador.html
│   ├── perfil-agricultor.html
│   ├── perfil-trabajador.html
│   ├── buscar-trabajadores.html
│   ├── historial-contrataciones.html
│   ├── historial-empleos.html
│   ├── estadisticas-agricultor.html
│   ├── estadisticas-trabajador.html
│   ├── postulaciones.html
│   ├── recomendaciones.html
│   ├── favoritos.html
│   ├── configuracion-agricultor.html
│   ├── configuracion-trabajador.html
│   ├── Beneficio.html
│   ├── Garantias.html
│   └── Términos y Condiciones.html
├── js/                     # Lógica JavaScript por módulo
├── assent/
│   ├── css/                # Hojas de estilo por vista
│   └── img/                # Imágenes y recursos visuales
└── static/
    └── uploads/            # Fotos de perfil y documentos subidos
```

---

## 👥 Roles de usuario

- **Agricultor** — Publica ofertas, gestiona contrataciones, califica trabajadores y consulta estadísticas.
- **Trabajador** — Se postula a empleos, gestiona su historial y recibe recomendaciones personalizadas.
- **Administrador** — Supervisa usuarios, gestiona reportes y modera la plataforma.

---

## ⚙️ Instalación y ejecución local

### Requisitos previos
- Python 3.8+
- MySQL corriendo localmente
- Base de datos `Agromach_V2` creada

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/AgroMach.git
cd AgroMach

# 2. Instalar dependencias
pip install flask flask-mysqldb flask-mail mysql-connector-python bcrypt werkzeug

# 3. Configurar la base de datos en conexion/conexion.py
# Ajustar host, user y password según tu entorno

# 4. Ejecutar el servidor
cd conexion
python app.py
```

El servidor arrancará en `http://localhost:5000`

---

## 🔐 Variables de entorno recomendadas

Aunque actualmente la configuración está en el código, se recomienda migrar a variables de entorno:

```env
DB_HOST=localhost
DB_NAME=Agromach_V2
DB_USER=root
DB_PASSWORD=tu_contraseña
SECRET_KEY=tu_clave_secreta
```

---

## 📡 API — Endpoints principales

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/registro.py` | Registro de nuevo usuario |
| POST | `/login.py` | Inicio de sesión |
| POST | `/logout` | Cerrar sesión |
| GET | `/api/get_jobs` | Listar ofertas de trabajo |
| POST | `/api/crear_oferta` | Crear oferta (agricultor) |
| POST | `/api/apply_job` | Postularse a una oferta |
| GET | `/api/buscar-trabajadores` | Buscar trabajadores disponibles |
| GET | `/api/estadisticas_agricultor` | Estadísticas del agricultor |
| GET | `/api/estadisticas_trabajador` | Estadísticas del trabajador |
| POST | `/api/upload-profile-photo` | Subir foto de perfil |
| POST | `/api/calificar_trabajador` | Calificar a un trabajador |
| GET | `/api/recomendaciones-empleos` | Recomendaciones personalizadas |
| GET | `/api/notificaciones` | Notificaciones del usuario |
| POST | `/api/request-password-reset` | Recuperación de contraseña |
| GET | `/api/get_nearby_jobs` | Empleos cercanos por ubicación |
| POST | `/api/reportar-usuario-v2` | Reportar usuario |
| GET | `/api/admin/reportes-pendientes` | Ver reportes (admin) |

---

## 📦 Historial de versiones

### v9.0 — Versión actual *(rama: main)*
- Sistema de notificaciones en tiempo real con marcado individual y masivo
- Soporte completo de geolocalización: empleos y trabajadores cercanos
- Sistema de reportes de usuarios con panel de administración
- Recuperación de contraseña por correo electrónico
- Integración OAuth con Google y Facebook
- Gestión de disponibilidad y preferencias de idioma del trabajador
- Calificaciones v2 con historial y posibilidad de eliminar valoración propia
- Endpoints duplicados saneados y rutas de API consolidadas

### v8.0
- Módulo de historial de empleos y contrataciones con estadísticas de cierre
- Flujo de acuerdos: finalizar, cancelar y actualizar pago de acuerdos
- Panel de estadísticas avanzadas para agricultores y trabajadores
- Búsqueda de trabajadores por habilidades
- Manejo de skills: agregar, listar y eliminar habilidades del trabajador

### v7.0
- Módulo de favoritos para guardar trabajadores destacados
- Módulo de recomendaciones personalizadas de empleo
- Soporte de documentos: subida, listado y visualización por usuario
- Configuración de cuenta: cambio de contraseña, notificaciones y preferencias
- Eliminación de cuenta con confirmación

### v6.0
- Perfil completo de trabajador con foto y documentos adjuntos
- Panel de administrador con gestión de usuarios (`/api/admin/users`)
- Módulo de postulaciones: aplicar y cancelar postulaciones
- Sistema de sesión persistente con validación en cada request

### v5.0
- Autenticación con sesiones Flask seguras (cookie HttpOnly + SameSite)
- Decorador `no_cache` para prevenir caché en rutas protegidas
- Login diferenciado por rol: agricultor, trabajador y administrador
- Dashboard separado por rol tras el inicio de sesión

### v4.0
- Módulo de búsqueda de trabajadores con filtros por ubicación y disponibilidad
- Flujo completo de contratación: crear oferta → postulación → aceptar/rechazar
- Duplicación de ofertas existentes
- Cierre y reapertura manual de ofertas

### v3.0
- Registro de usuarios con validación de datos y hash de contraseña con bcrypt
- Módulo de configuración de perfil para agricultores y trabajadores
- Vistas HTML diferenciadas por rol: agricultor, trabajador y administrador
- Servicio de archivos estáticos (CSS, JS, imágenes) desde Flask

### v2.0
- Conexión a base de datos MySQL con manejo automático de múltiples contraseñas
- Función `execute_query` centralizada con soporte para SELECT, INSERT, UPDATE y DELETE
- Rutas básicas de API REST: obtener trabajos y postularse
- Primera versión del frontend HTML con vistas de login y registro

### v1.0
- Estructura inicial del proyecto
- Definición de roles: Agricultor, Trabajador y Administrador
- Configuración base de Flask y módulo de conexión MySQL
- Prototipo de vistas HTML estáticas

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.

---

> Desarrollado con 💚 para el sector agrícola colombiano.
