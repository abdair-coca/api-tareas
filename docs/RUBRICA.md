# Rúbrica de Evaluación — GL10 (sobre 100 pts)

**Estudiante:** Abdair Coca · **GitHub:** [@abdair-coca](https://github.com/abdair-coca)
**Repositorio:** https://github.com/abdair-coca/api-tareas · **Tag de entrega:** `v1.0.0`
**Materia:** INF560 – Desarrollo Web Backend · UATF

| # | Criterio | Descripción | Evidencia en el repo | Pts | Logrado |
|---|----------|-------------|----------------------|-----|---------|
| 1 | **Proyecto y PostgreSQL** | Proyecto `api-tareas` creado; migraciones corren sin errores contra PostgreSQL. | `.env` (pgsql, DB `api_tareas`), salida `migrate` en [`docs/EVIDENCIAS.md`](EVIDENCIAS.md) | 10 | **10** |
| 2 | **Capa de API habilitada** | `install:api` ejecutado; `routes/api.php` creado y verificado con `route:list`. | [`routes/api.php`](../routes/api.php), `route:list` en EVIDENCIAS | 10 | **10** |
| 3 | **Modelo y migración** | Tabla `tareas` con sus columnas; modelo con `$fillable` y casts correctos. | [`app/Models/Tarea.php`](../app/Models/Tarea.php), [migración](../database/migrations) | 15 | **15** |
| 4 | **Validación y Resource** | `TareaRequest` con reglas válidas; `TareaResource` con formato de salida adecuado. | [`TareaRequest.php`](../app/Http/Requests/TareaRequest.php), [`TareaResource.php`](../app/Http/Resources/TareaResource.php) | 20 | **20** |
| 5 | **Controlador CRUD** | `apiResource` activo; los cinco métodos devuelven JSON y los códigos correctos. | [`Api/TareaController.php`](../app/Http/Controllers/Api/TareaController.php) | 25 | **25** |
| 6 | **Pruebas y evidencias** | Ciclo CRUD probado en Postman/cURL con capturas, incluidos 404 y 422. | [`docs/EVIDENCIAS.md`](EVIDENCIAS.md), [colección Postman](../postman/api-tareas.postman_collection.json) | 20 | **20** |
| | | | **TOTAL** | **100** | **100** |

## Justificación por criterio

1. **Proyecto y PostgreSQL (10/10).** `composer create-project laravel/laravel api-tareas`. `.env` apunta a `DB_CONNECTION=pgsql`, base `api_tareas` (owner `sales_user`). `php artisan migrate` corrió las migraciones base + `tareas` sin errores (ver EVIDENCIAS).
2. **Capa de API (10/10).** `php artisan install:api` generó `routes/api.php` (prefijo `/api`) e instaló Sanctum (tabla `personal_access_tokens` para la GL11). `route:list --path=api` muestra las 5 rutas.
3. **Modelo y migración (15/15).** Migración define `titulo`, `descripcion` (nullable), `completada` (boolean default false), `vence_el` (date nullable) + timestamps. Modelo `Tarea` con `$fillable` y casts (`completada`→boolean, `vence_el`→date).
4. **Validación y Resource (20/20).** `TareaRequest::authorize()` = `true`; reglas `required|string|max:255`, `nullable`, `boolean`, `nullable|date`. `TareaResource` expone solo los campos elegidos, renombra `created_at`→`creada_el` (ISO-8601) y formatea `vence_el`.
5. **Controlador CRUD (25/25).** `Route::apiResource` + `Api\TareaController`: `index` (200, paginado 10), `store` (201), `show` (200), `update` (200), `destroy` (204). 404 vía route-model binding, 422 vía Form Request. Todo devuelve JSON.
6. **Pruebas (20/20).** Ciclo CRUD completo verificado con cURL: 201, 200, 200, **404**, **422**, 200, **204**. Colección Postman `api-tareas` con una petición por endpoint y `Accept: application/json`.

## Entregables (sección 5 de la guía)

- [x] Repositorio Git `api-tareas` con commits incrementales por actividad.
- [x] `README.md` con instalación y lista de endpoints.
- [x] Colección de Postman exportada (`postman/api-tareas.postman_collection.json`).
- [x] Evidencias de pruebas con 404 y 422 (`docs/EVIDENCIAS.md`; exportable a PDF).
- [x] Tag `v1.0.0`.
