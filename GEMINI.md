Documentación Técnica: FarmaEnCasa (v1.5.0)

1. Descripción General del Proyecto

FarmaEnCasa es una aplicación web multiplataforma (Cliente/Servidor) diseñada como superfarmacia en línea con entrega express en 15 minutos, enfocada en la gestión de inventario, catálogo público enriquecido, pedidos a domicilio con confirmación por correo electrónico (código OTP de 6 dígitos) y seguimiento en tiempo real. El sistema cuenta con una tienda pública para clientes y un panel administrativo privado protegido mediante autenticación segura con JWT.

- Frontend (Vercel): https://farma-en-casa.vercel.app (Panel administrativo en /admin)
- Backend API (Render): https://farmaencasa.onrender.com (documentación interactiva en /docs)

2. Arquitectura y Stack Tecnológico

El proyecto utiliza una arquitectura de Cliente-Servidor (Frontend-Backend separados), desplegada en la nube:

Backend (API REST - Desplegado en Render)

Framework: FastAPI (Python 3.11.11 en Render mediante render.yaml)

Servidor ASGI: Uvicorn (puerto dinámico vía variable de entorno PORT)

Base de Datos: PostgreSQL en producción (vía `DATABASE_URL` y driver `psycopg[binary]` / psycopg3 con `postgresql+psycopg://`, `pool_pre_ping=True` y `pool_recycle=300`) y SQLite (`farma.db`) como respaldo automático en desarrollo local, con migraciones seguras de columnas al iniciar.

ORM y Validación: SQLAlchemy y Pydantic (`backend/schemas.py`).

Configuración por entorno: `SECRET_KEY`, `ALLOWED_ORIGINS` (CORS dinámico), `DATABASE_URL`, `PORT` y credenciales de correo transaccional (`BREVO_API_KEY`, `MAIL_FROM`, `MAIL_FROM_NAME`, o alternativas `RESEND_API_KEY` / `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`) documentadas en `backend/.env.example`.

Correo Transaccional (OTP): Brevo REST API (HTTPS puerto 443, opción recomendada en Render), Resend API o Gmail SMTP, con modo demostración de respaldo cuando no hay proveedor configurado.

Seguridad:

PyJWT (HS256) para la generación y validación de tokens JSON Web Tokens (JWT).

passlib y bcrypt (v3.2.2) para el hashing y salting de contraseñas.

HMAC-SHA256 (usando `SECRET_KEY`) para el cifrado de códigos OTP de 6 dígitos antes de almacenarlos en base de datos.

slowapi para la prevención de ataques de fuerza bruta y Rate Limiting.

Frontend (SPA - Single Page Application - Desplegado en Vercel)

Librería/Framework: React.js (v19)

Herramienta de Construcción: Vite (Root Directory: frontend)

Estilos y Recursos: CSS responsivo tipo superfarmacia (`frontend/src/App.css`, `frontend/src/index.css`) e imágenes de departamentos y banners en `frontend/public/images/`.

Peticiones HTTP: fetch API nativa con manejo de Headers para autenticación (Bearer Token) y URL del backend configurable mediante `VITE_API_URL` (plantilla en `frontend/.env.example`).

3. Modelo de Base de Datos (Relacional)

Estructurado con SQLAlchemy (PostgreSQL en producción / SQLite en desarrollo local) con cuatro entidades principales (`backend/models.py`):

Usuarios (`usuarios`): `id`, `username` (único), `hashed_password`.

Medicamentos (`medicamentos`): `id`, `nombre` (único), `precio`, `stock`, `es_controlado`, `categoria`, `presentacion`, `descripcion`, `imagen_url`.

Pedidos (`pedidos`): `id`, `cliente_nombre`, `telefono`, `correo`, `direccion`, `detalle_productos` (JSON en texto), `total`, `estado` (`Pendiente`/`En camino`/`Entregado`/`Cancelado`), `fecha_creacion` (y compatibilidad opcional con `cantidad` y `medicamento_id`).

Códigos de Verificación (`codigos_verificacion`): `id`, `correo`, `telefono`, `codigo_hash`, `expira_en`, `intentos`, `usado`, `creado_en`.

4. Reglas de Negocio Implementadas

Gestión de Stock: Un cliente no puede solicitar un pedido si la cantidad supera el stock actual del medicamento. El stock se valida al solicitar el código OTP y se descuenta de forma atómica al confirmar el pedido. El administrador puede reabastecer piezas rápidamente (`+25` / `+50`) o resincronizar el catálogo inicial.

Confirmación de Pedidos por Correo (OTP): El checkout se realiza en 2 pasos. Antes de registrar un pedido, se envía un código de seguridad de 6 dígitos al correo del cliente (`POST /pedidos/enviar-codigo`) con vigencia de 5 minutos, máximo 5 intentos fallidos, almacenamiento hasheado con HMAC-SHA256 y protección contra reutilización.

Validación de Datos: El nombre del cliente requiere mínimo 2 caracteres, el teléfono mínimo 10 dígitos, el correo mínimo 5 caracteres, la dirección mínimo 4 caracteres y el código OTP exactamente 6 dígitos numéricos.

Envío Express y Beneficios: Promesa de entrega express en 15 minutos en zona metropolitana (horario de 7:00 a 23:00 hrs, plataforma 24/7) y envío gratis en compras a partir de `$399 MXN`.

Seguridad y Límite de Peticiones (Rate Limiting): Los endpoints `POST /pedidos/enviar-codigo` y `POST /pedidos` están limitados a un máximo de 5 peticiones por minuto por dirección IP para evitar saturación o spam.

Control de Acceso (RBAC básico): Solo los usuarios con credenciales válidas (Administrador) pueden generar un token de sesión (válido por 60 minutos) y acceder a las rutas protegidas (`POST /medicamentos`, `PATCH /medicamentos/{id}`, `GET /pedidos`, `PATCH /pedidos/{id}`).

5. Estado Actual del Proyecto (Lo que ya está hecho)

[x] Diseño e implementación completa de la API REST en FastAPI (`/`, `/health`, `/seed`, `/crear-admin`, `/token`, `GET/POST /medicamentos`, `PATCH /medicamentos/{id}`, `POST /pedidos/enviar-codigo`, `POST /pedidos`, `GET /pedidos/rastreo/{telefono}`, `GET /pedidos`, `PATCH /pedidos/{id}`).

[x] Conexión con PostgreSQL en la nube (`psycopg[binary]` / psycopg3, `pool_pre_ping=True`, `pool_recycle=300`) manteniendo respaldo automático con SQLite (`farma.db`) en local y migraciones seguras de columnas existentes.

[x] Integración de dependencias de seguridad, encriptación (`PyJWT`, `passlib`, `bcrypt`, `slowapi`, HMAC-SHA256) y endurecimiento de CORS en producción (`ALLOWED_ORIGINS="https://farma-en-casa.vercel.app"`, métodos `GET, POST, PATCH, OPTIONS`, cabeceras `Authorization, Content-Type`).

[x] Despliegue (Deployment) completado y verificado en producción: Backend en Render (`render.yaml`) y Frontend en Vercel comunicándose correctamente.

[x] Rediseño completo estilo superfarmacia en React con 4 vistas dinámicas (Tienda/Catálogo Público, Seguimiento de Pedido, Login de Empleados y Panel de Administración), 8 departamentos con imágenes, catálogo inicial de 27 productos en `/seed`, buscador en vivo, filtros por departamento y tipo de receta, ordenamiento, entrega express en 15 minutos y carrito deslizable con barra de envío gratis desde `$399 MXN`.

[x] Módulo completo de gestión de pedidos y rastreo en tiempo real: checkout con carrito y descuento atómico de stock, seguimiento público por teléfono con barra de progreso visual, historial de órdenes y polling automático cada 15 segundos, además de la pestaña "Pedidos Recibidos" en el Panel de Administración.

[x] Confirmación de pedidos con código OTP de 6 dígitos por correo electrónico: tabla `codigos_verificacion`, envío vía Brevo REST API / Resend / SMTP (con modo demo), checkout en 2 pasos con temporizador de reenvío y visualización de correo verificado en seguimiento y panel admin.

[x] Gestión avanzada de inventario en el Panel de Administración: alta de productos con metadatos completos, botones de reabastecimiento rápido (`+25` / `+50` piezas vía `PATCH /medicamentos/{id}`) y botón para sincronizar/reabastecer el catálogo inicial (`/seed`).

[x] Persistencia de sesión (`token`) y último teléfono consultado (`telefono_rastreo`) en `localStorage`, validación robusta de `VITE_API_URL` y compatibilidad multiplataforma (Windows/macOS/Linux).

[x] Documentación principal del repositorio en `README.md` y limpieza/optimización de `backend/requirements.txt`.

6. Siguientes Pasos (Pendientes)

1. Documentación Académica Final: Generación de diagramas de arquitectura, diagrama entidad-relación (ER) con las 4 tablas actuales (`usuarios`, `medicamentos`, `pedidos`, `codigos_verificacion`) y manuales de usuario para el reporte final.

2. Verificación Continua en Producción: Confirmar periódicamente variables de entorno en Render (`DATABASE_URL`, `ALLOWED_ORIGINS`, `BREVO_API_KEY`, `MAIL_FROM`) y pruebas end-to-end del flujo completo de compra con OTP y rastreo en vivo.
