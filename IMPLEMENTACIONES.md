# OrdenYa — Implementaciones

Inventario completo de funcionalidades implementadas en el proyecto **OrdenYa / PGSOrders** (Laravel 12 API + React 19 SPA, gestión de órdenes de trabajo de Porgesa).

---

## 1. Arquitectura general

| Capa | Tecnología | Despliegue |
|------|-----------|------------|
| Frontend | React 19 + Vite + TypeScript + Recharts + Laravel Echo | Vercel (`orden-ya.vercel.app`) |
| Backend | Laravel 12 + Sanctum + Reverb (WebSockets) | Render (`ordenya-backend.onrender.com`) |
| Base de datos | MySQL 8 | Clever Cloud (`ordenes_trabajo`) |
| Tiempo real | Laravel Reverb + Pusher protocol | Render (mismo servicio) |

Roles: `admin`, `supervisor`, `trabajador`. Departamentos: `Taller`, `Instalacion`.

---

## 2. Backend

### 2.1 Autenticación (Sanctum)
- `POST /auth/login` — público, throttle 10/min, devuelve `{ user, token }` y cookie HTTP-only.
- `POST /auth/logout` — revoca token actual.
- `GET /auth/me` — usuario autenticado.
- `GET/PUT /auth/profile` — ver/editar perfil propio (sin cambio de rol).
- Middleware custom `CheckRole` (`role:admin,supervisor,trabajador`) y `CookieTokenMiddleware` (extrae token de cookie a header).

### 2.2 Gestión de usuarios
- CRUD completo: `GET/POST/PUT/DELETE /users` (admin), `GET /users/{id}` (admin/supervisor).
- Salvaguardas: no auto-borrado, no borrar último admin.
- `GET /users/{id}/sessions` — sesiones del usuario filtrables por fecha.
- `GET /users/{id}/stats` — KPIs agregados (horas, piezas, órdenes) con rango from/to.
- `GET /users/{id}/orders/{wo}/sessions` — sesiones por orden específica.

### 2.3 Órdenes de trabajo
**CRUD y operaciones bulk:**
- `GET /work-orders` — filtrado por rol (trabajador → solo asignadas; supervisor → su depto).
- `POST/PUT/DELETE /work-orders[/{id}]` — supervisor restringido a su depto, no borrar con sesiones activas.
- `POST /work-orders/{id}/duplicate` — clona con departamentos, fases y trabajadores; sufijo `-COPY`, `-COPY2`...
- `POST /work-orders/bulk` — acciones masivas: `delete` o `set_prioridad`.
- `POST /work-orders/{id}/upload-image` — imagen en `public/storage/work-orders`.

**Gestión de departamentos en orden:**
- `POST .../add-department` — activar departamento adicional.
- `POST .../add-workers` — asignar trabajadores al depto.
- `POST .../remove-worker` — desasignar (cierra sesiones abiertas).
- `DELETE .../departments/{dept}` — eliminar depto (rechaza si tiene sesiones).
- `PUT .../departments/{dept}/phases` — alternar fases activas.
- `PUT .../departments/{dept}/workers/{w}/piezas` — cuota individual de piezas.

**Sesiones de trabajo (fichaje):**
- `GET /sessions/active` — sesión abierta del usuario actual.
- `POST .../start` — inicia timer (valida depto no finalizado, fase activa, usuario asignado; cierra sesiones de otras órdenes).
- `POST .../pause` — pausa (registra piezas, cap por cuota, sanea notas con `strip_tags`).
- `POST .../stop` — detiene, registra piezas, dispara notificaciones y auto-finalización si corresponde.
- `POST .../manual-session` — entrada retroactiva (≤30 días, sin fechas futuras, valida `inicio < fin`).
- `PUT /work-sessions/{id}` — editar sesión existente (registra cambios).
- `POST /work-orders/generic-start` — crea/encuentra orden `GEN-{keyword}` (Limpieza, Mantenimiento, etc.).

**Finalización y aprobación:**
- `POST .../finalize-department` — cierra depto (requiere todos los trabajadores aprobados).
- `POST .../finalize` — cierra orden (requiere todos los deptos finalizados).
- `POST .../reopen` — reabre orden cerrada.
- `POST .../departments/{d}/workers/{w}/approve` — supervisor aprueba cuota completada.

**Auditoría:**
- `GET /work-orders/{id}/audit` — últimas 50 entradas del registro (created/updated/deleted/duplicated/auto-finalized/reopened).

### 2.4 Catálogo de piezas
- CRUD `GET/POST/PUT/DELETE /piezas[/{id}]`.
- Sube foto a `public/storage/piezas` (máx 5MB).
- Rechaza borrado si la pieza está en uso por alguna orden (integridad referencial).

### 2.5 Notificaciones
- `GET /notifications` — 30 más recientes del usuario.
- `POST /notifications/mark-all-read` — marcar todas leídas.
- `POST /notifications/{id}/approve` — supervisor aprueba completitud (sólo tipo `worker_completion_approval`).
- Tipos: `order_created`, `worker_completion_approval`, `worker_completion_approved`, `work_order_completed`.

### 2.6 Tiempo real (broadcasting)
- **Evento público `WorkOrdersChanged`** en canal `work-orders` con acciones: `created | updated | deleted | session | finalized | reopened | approved`.
- **Evento privado `NotificationCreated`** en canal `App.Models.User.{id}` para inbox push.
- Handshake `POST /broadcasting/auth` con Sanctum.

### 2.7 Modelos y relaciones
- `User` (rol, departamento)
- `WorkOrder` 1:N `WorkOrderDepartment` 1:N `WorkOrderPhase`
- `WorkOrderDepartment` 1:N `WorkOrderDepartmentWorker` (cuota + aprobación)
- `WorkOrder` 1:N `WorkSession` (timer, piezas, notas)
- `WorkOrder` N:1 `Pieza`
- `Department` 1:N `Phase` (fase con flag `pieces_from` = donde se cuentan piezas)
- `Notification`, `AuditLog`

### 2.8 Migraciones (14)
Esquema en 3NF: `work_orders`, `departments`, `phases`, `work_order_departments`, `work_order_phases`, `work_order_department_workers`, `work_sessions`, `piezas`, `audit_logs`, `notifications`, `users`, `personal_access_tokens`.

### 2.9 Seeder de demo
- 6 usuarios (1 admin, 2 supervisores, 3 trabajadores) — password `admin123`.
- 2 departamentos con 6 fases: Taller (Cortar/Doblar/Soldar/Pintar) + Instalación (Preparar/Instalación).
- 8 piezas (P-001…P-008), 20 órdenes (V26-0001…V26-0020), ~90 sesiones distribuidas 30 días.

---

## 3. Frontend

### 3.1 Rutas y guardias
- `PrivateRoute` con `allowedRoles[]` — redirige a `/login` o `/404`.
- `/` Landing, `/login`, `/404`.
- `/admin/*`, `/supervisor/*`, `/trabajador/*` con dashboards anidados.

### 3.2 Páginas Admin
- **KPIPanel** — KPIs (órdenes activas/finalizadas, horas, piezas/hora), tendencia 30 días, donut por depto, top 5 trabajadores, próximas a vencer.
- **WorkOrdersList** — tabla filtrable (código, prioridad, estado, depto, fecha) con acciones bulk.
- **WorkOrderForm** — crear/editar con selector multi-depto, fases (checkboxes), trabajadores (multi-select), auto-distribución de unidades.
- **WorkOrderDetail** — detalle completo + QR + auditoría + sesiones + galería + acciones (editar, duplicar, finalizar, reabrir, eliminar).
- **UsersList / UserForm / UserDetail** — CRUD usuarios + stats y log de sesiones.
- **PiezasList / PiezaForm** — CRUD piezas con foto.
- **Profile** — edición propia.

### 3.3 Páginas Supervisor
Igual que Admin pero con depto pre-filtrado, restricciones por departamento y **flujo de aprobación** en `WorkOrderDetail` (botón "Aprobar" por trabajador con cuota completada).

### 3.4 Páginas Trabajador
- **TrabajadorOrdenes** — accesos rápidos (Limpieza, Mantenimiento, Búsqueda) + entrada manual.
- **TrabajadorWorkOrdersList** — "Mis Trabajos" con fases tipo acordeón y controles play/pause/stop.
- **TrabajadorWorkOrderDetail** — timer flotante, selector de fase, contador de piezas, escáner QR, sesión manual.
- **DiarioTrabajador** — sesiones del día agrupadas por orden con totales (horas, piezas).

### 3.5 Componentes reutilizables
- **FloatingTimer** — sticky bottom-right, segundos transcurridos, piezas, play/pause/stop. Visible si hay sesión activa.
- **QRScanner** — cámara con `html5-qrcode`, auto-navega a la orden.
- **NotificationBell** — dropdown con badge de no leídas, push en tiempo real vía Echo.
- **ConfirmDialog** + `useConfirm()` hook.
- **ErrorBoundary** — fallback con botón de recarga.
- **InstallPWAButton** — prompt de instalación PWA.
- **LineChart / DonutChart / StatsGrid** — visualizaciones Recharts.
- **FilterBar**, **Spinner**, **ImageModal**, **Sidebar**, **Topbar**.

### 3.6 Servicios (API)
- `authService` — login/logout + detección de errores de auth.
- `workOrderService` — todos los endpoints de órdenes/sesiones/finalización.
- `userService` — CRUD + sessions + stats + fichajes.
- `reportService` — KPIs y gráficos.
- `http` (axios) — interceptores: añade `Authorization`, maneja 401 → `/login`.
- `echo` — conexión Reverb, canales públicos y privados, `disconnectEcho()`.

### 3.7 Contextos
- **AuthContext** — `user`, `isAuthenticated`, `login`, `logout`, `updateUser`. Flag `pgs-session` (7 días).
- **ThemeContext** — claro/oscuro, persistido en localStorage.
- **MobileNavContext** — sidebar móvil.
- **ConfirmProvider** — diálogos de confirmación basados en promesas.

### 3.8 Hooks
- `useAuth()` — acceso al contexto de auth.
- `useWorkOrdersChannel()` — suscripción Reverb + refetch automático ante eventos.

---

## 4. Funcionalidades transversales

### 4.1 Tiempo real
- WebSockets vía Reverb; eventos disparan refresco de listas y notificaciones push.
- Polling de respaldo cada 60s si la conexión falla.

### 4.2 PWA
- `manifest.webmanifest` + service worker (`sw.js`).
- Instalable en Android/iOS/desktop con `InstallPWAButton`.
- Caché offline en pantallas de trabajador.

### 4.3 Flujo QR
- Backend genera `qr_codigo = {FRONTEND_URL}/trabajador/ordenes/{id}` al crear la orden.
- Frontend lo muestra (imagen escaneable) y el trabajador lo lee con `QRScanner`.

### 4.4 Modo oscuro y responsive
- Toggle en Topbar con persistencia.
- Sidebar plegable en móvil, tablas con scroll horizontal, FloatingTimer adaptado.

---

## 5. Seguridad y calidad

- Sanctum Bearer + cookie HttpOnly, throttle 10/min en login.
- Middleware de rol en todos los endpoints sensibles.
- Restricciones de supervisor por `departamento`.
- Validaciones Laravel con mensajes en español (`lang/es/validation.php`).
- Cap de piezas por cuota asignada, sin auto-borrado, sin borrar último admin.
- Concurrencia: una sola sesión abierta por orden.
- Integridad referencial: no borrar piezas en uso.
- `strip_tags()` en notas, validación de imágenes (image, ≤5MB).
- AuditLog con usuario + timestamp para todas las acciones críticas.
- Respuestas JSON consistentes: `{ message, errors?, denied_ids? }` con códigos 201/204/403/409/422.

---

## 6. Despliegue (DevOps)

### 6.1 Producción
- **Render** (Docker, free, Frankfurt): `render.yaml` define servicio `ordenya-backend`, health check `/up`, env vars marcadas `sync: false` (rellenar en dashboard).
- **Vercel**: root `frontend`, framework Vite, var `VITE_API_URL`, SPA rewrites en `vercel.json`.
- **Clever Cloud**: MySQL DEV 10MB, 5 conexiones.
- Auto-deploy en `git push main`.
- `docker-start.sh`: clear cache → config cache → migrate --force → reverb (bg) + artisan serve (fg).

### 6.2 Local (Windows)
- `start.bat` — abre 3 ventanas: backend (8000), reverb (8080), frontend (5173).
- `stop.bat` — mata procesos en esos puertos.

### 6.3 Comandos clave
```bash
# Backend
cd backend && php artisan serve
php artisan reverb:start
php artisan migrate && php artisan db:seed
./vendor/bin/pint

# Frontend
cd frontend && npm run dev
npm run build && npm run lint
```

---

## 7. Cuentas de demo

| Rol | Email | Password |
|-----|-------|----------|
| Admin | admin@admin.com | admin123 |
| Supervisor (Taller) | carlos@supervisor.com | admin123 |
| Supervisor (Instalación) | ana@supervisor.com | admin123 |
| Trabajador (Taller) | maria@trabajador.com | admin123 |
| Trabajador (Instalación) | luis@trabajador.com | admin123 |
| Trabajador (Instalación) | marcos@trabajador.com | admin123 |

---

## 8. Resumen por objetivos

| # | Objetivo | Estado | Implementación |
|---|----------|--------|----------------|
| O1 | Modelado 3NF | ✅ | 11 entidades, 14 migraciones |
| O2 | Autenticación y roles | ✅ | Sanctum + middleware `CheckRole` + salvaguardas |
| O3 | Modos de fichaje | ✅ | Timer play/pause/stop, manual retroactivo, QR, genérico |
| O4 | Tiempo real | ✅ | Reverb WebSockets + Echo + polling fallback |
| O5 | PWA | ✅ | Manifest + SW + InstallPWAButton + offline |
| O6 | Analítica | ✅ | KPIPanel con line/donut/ranking |
| O7 | Despliegue cloud | ✅ | Render + Vercel + Clever Cloud (free tier) |
