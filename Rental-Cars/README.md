# Rental Car System (Full Stack)

Bienvenido al repositorio del sistema de gestión de alquiler de vehículos. Esta solución integral permite a los usuarios explorar un auto, registrarse y realizar reservas en tiempo real, mientras ofrece a los administradores un panel de control avanzado para gestionar el inventario y los estados de alquiler.

El proyecto destaca por una arquitectura moderna, separando el frontend (Angular 19) del backend (Node.js/Express) y utilizando contenedores para el despliegue.

## Stack Tecnológico

El proyecto está construido utilizando las últimas tecnologías web y prácticas de DevOps:

### Frontend (Cliente)
* **Framework:** [Angular 19](https://angular.io/) (Última versión estable)
* **Lenguaje:** TypeScript
* **UI/UX:**
    * [Angular Material](https://material.angular.io/) (Componentes visuales de alto nivel)
    * [Bootstrap 5](https://getbootstrap.com/) (Sistema de grillas y utilidades responsive)
* **Gestión de Estado & Formularios:** Reactive Forms para validaciones complejas.
* **Comunicación:** Angular HttpClient con **Interceptores** para manejo de tokens y errores.
* **Seguridad:** Guards para protección de rutas.

### Backend (Servidor & Datos)
* **Runtime:** Node.js con Express.
* **Base de Datos:** PostgreSQL (Modelo relacional normalizado).
* **Infraestructura:** Docker & Docker Compose.

## Funcionalidades del Sistema

### Usuarios (Público & Registrados)
* **Landing Page:** Bienvenida y búsqueda rápida.
* **Auth:** Sistema seguro de Login y Registro.
* **Catálogo Interactivo:** Visualización de autos con filtros dinámicos (texto, disponibilidad, precio).
* **Detalle de Autos:** Ficha técnica, galería de fotos y calculadora de precio estimado.
* **Mis Alquileres:** Historial personal y estado de reservas activas.

### Panel Administrativo (Backoffice)
* **Gestión de Inventario (ABM):** Crear, editar y dar de baja autos; subir imágenes y actualizar precios.
* **Control de Reservas:** Visualización global de alquileres, cambio de estados (Pendiente -> Aprobado -> Finalizado) y cancelaciones.
* **Seguridad:** Acceso restringido mediante Guards específicos para roles de administrador.

## Estructura del Proyecto (Frontend)

El código del cliente sigue una arquitectura modular y escalable:

* `src/app/auth`: **Guards e Interceptores** para manejo de seguridad (JWT) y protección de rutas.
* `src/app/components`: Componentes de presentación (Login, Registro, Dashboard, Cards de autos).
* `src/app/shared`: **Servicios** (API calls centralizadas) y **Entidades** (Interfaces/Modelos de datos TypeScript).
* `src/app/environments`: Configuración de variables de entorno para Dev/Prod.

## Instalación y Ejecución

Puedes ejecutar el proyecto utilizando Docker (recomendado para ver el sistema completo) o manualmente para desarrollo.

### Opción A: Inicio Rápido con Docker
Si tienes Docker instalado, levanta todo el entorno (Base de datos + Backend + Frontend) con un solo comando:

```bash
docker-compose up --build
```
El sistema estará disponible en http://localhost:4200.

### Opción B: Desarrollo Manual 🛠️

1.  **Clonar el repositorio:**
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    cd rental-car-system
    ```

2.  **Configurar Backend y Base de Datos:**
    Asegúrate de tener una instancia de PostgreSQL y MongoDB corriendo y configura tus credenciales en el archivo `.env` dentro de la carpeta `backend`.
    ```bash
    cd backend
    npm install
    npm run start:dev
    ```

3.  **Configurar Frontend:**
    Abre una nueva terminal. Verifica el archivo `src/app/environments/environment.ts` (por defecto apunta a `http://localhost:3000/api`).
    ```bash
    cd frontend
    npm install
    npm run start
    ```
    La aplicación se abrirá automáticamente en `http://localhost:4200/`.

---
## Contribución
¡Las contribuciones son bienvenidas!

1.  Haz un Fork del proyecto.
2.  Crea una rama para tu funcionalidad (`git checkout -b feature/nueva-funcionalidad`).
3.  Haz Commit de tus cambios (`git commit -m 'Agrega nueva funcionalidad'`).
4.  Haz Push a la rama (`git push origin feature/nueva-funcionalidad`).
5.  Abre un Pull Request.
---
## Autor

**Thomas Ulises Gonzalez**
* [LinkedIn](https://www.linkedin.com/in/ThomasUGonzalez)
* [Email](mail:thomasulisesgonzalez@gmail.com)
