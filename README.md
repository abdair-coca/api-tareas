# api-tareas — API REST (GL10)

API REST pública construida en **Laravel 13 / PHP 8.3+** sobre **PostgreSQL**, que expone el recurso `Tarea` mediante un CRUD RESTful completo.
Materia **INF560 – Desarrollo Web Backend** · UATF · Guía de Laboratorio N° 10.

> En la GL11 este mismo proyecto se asegurará con **Laravel Sanctum** (ya instalado por `install:api`, tabla `personal_access_tokens` vacía por ahora).

## Stack

- Laravel 13
- PHP 8.3+
- PostgreSQL
- Laravel Sanctum (instalado, sin usar todavía)

## Instalación

```bash
# 1. Clonar e instalar dependencias
git clone https://github.com/abdair-coca/api-tareas.git
cd api-tareas
composer install

# 2. Entorno
cp .env.example .env
php artisan key:generate
```

Configura la conexión en `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=api_tareas
DB_USERNAME=sales_user
DB_PASSWORD=admin
```

Crea la base de datos y corre las migraciones:

```bash
psql -U postgres -c "CREATE DATABASE api_tareas OWNER sales_user;"
php artisan install:api      # crea routes/api.php + Sanctum (solo la 1ª vez)
php artisan migrate
php artisan serve
```

La API queda disponible en `http://127.0.0.1:8000/api`.

## Endpoints

Todas las peticiones deben enviar la cabecera `Accept: application/json`.

| Método | Ruta                | Acción  | Éxito | Descripción              |
|--------|---------------------|---------|-------|--------------------------|
| GET    | `/api/tareas`       | index   | 200   | Listar tareas (paginadas, 10/pág) |
| POST   | `/api/tareas`       | store   | 201   | Crear una tarea          |
| GET    | `/api/tareas/{id}`  | show    | 200   | Ver una tarea            |
| PUT    | `/api/tareas/{id}`  | update  | 200   | Actualizar una tarea     |
| DELETE | `/api/tareas/{id}`  | destroy | 204   | Eliminar una tarea       |

### Códigos de error

- `404 Not Found` — el recurso no existe (route-model binding).
- `422 Unprocessable Entity` — falló la validación (devuelve `errors`).

### Campos del recurso (`Tarea`)

| Campo        | Tipo            | Reglas                       |
|--------------|-----------------|------------------------------|
| `titulo`     | string          | `required\|string\|max:255`  |
| `descripcion`| string\|null    | `nullable\|string`           |
| `completada` | boolean         | `boolean` (default `false`)  |
| `vence_el`   | date\|null      | `nullable\|date`             |

El JSON de salida lo da `TareaResource`: renombra `created_at` → `creada_el` (ISO-8601) y formatea `vence_el` como fecha (`Y-m-d`).

## Ejemplos cURL

```bash
# Crear (201)
curl -X POST http://127.0.0.1:8000/api/tareas \
  -H "Accept: application/json" \
  -d "titulo=Preparar laboratorio" \
  -d "descripcion=Guia 10 API REST" \
  -d "vence_el=2026-07-01"

# Listar (200)
curl http://127.0.0.1:8000/api/tareas -H "Accept: application/json"

# Ver (200) / inexistente (404)
curl http://127.0.0.1:8000/api/tareas/1   -H "Accept: application/json"
curl http://127.0.0.1:8000/api/tareas/999 -H "Accept: application/json"

# Validación fallida (422)
curl -X POST http://127.0.0.1:8000/api/tareas -H "Accept: application/json" -d "descripcion=sin titulo"

# Actualizar (200) / Eliminar (204)
curl -X PUT    http://127.0.0.1:8000/api/tareas/1 -H "Accept: application/json" -d "titulo=Tarea actualizada&completada=1"
curl -X DELETE http://127.0.0.1:8000/api/tareas/1 -H "Accept: application/json"
```

## Pruebas

Colección de Postman incluida: [`postman/api-tareas.postman_collection.json`](postman/api-tareas.postman_collection.json).
Evidencias de las pruebas (incluidos 404 y 422): [`docs/EVIDENCIAS.md`](docs/EVIDENCIAS.md).

## Estructura relevante

```
app/Http/Controllers/Api/TareaController.php   # CRUD apiResource
app/Http/Requests/TareaRequest.php             # validación
app/Http/Resources/TareaResource.php           # formato de salida
app/Models/Tarea.php                           # modelo ($fillable, casts)
database/migrations/*_create_tareas_table.php  # esquema
routes/api.php                                 # Route::apiResource
```

## Autor

Abdair Coca — [github.com/abdair-coca](https://github.com/abdair-coca)
