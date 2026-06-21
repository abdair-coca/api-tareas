# Evidencias de pruebas — GL10 api-tareas

Pruebas ejecutadas con `cURL` contra `http://127.0.0.1:8000/api`, servidor `php artisan serve`, base **PostgreSQL** `api_tareas`. Todas las peticiones envían `Accept: application/json`.

Verificación de rutas (`php artisan route:list --path=api`):

```
GET|HEAD  api/tareas            tareas.index   › Api\TareaController@index
POST      api/tareas            tareas.store   › Api\TareaController@store
GET|HEAD  api/tareas/{tarea}    tareas.show    › Api\TareaController@show
PUT|PATCH api/tareas/{tarea}    tareas.update  › Api\TareaController@update
DELETE    api/tareas/{tarea}    tareas.destroy › Api\TareaController@destroy
```

---

## 1. Crear tarea — `POST /api/tareas` → **201 Created**

```bash
curl -X POST http://127.0.0.1:8000/api/tareas -H "Accept: application/json" \
  -d "titulo=Preparar laboratorio" -d "descripcion=Guia 10 API REST" -d "vence_el=2026-07-01"
```

```
HTTP 201
{"data":{"id":1,"titulo":"Preparar laboratorio","descripcion":"Guia 10 API REST","completada":null,"vence_el":"2026-07-01","creada_el":"2026-06-21T02:33:47+00:00"}}
```

Segunda tarea (`completada=1`):

```
HTTP 201
{"data":{"id":2,"titulo":"Segunda tarea","descripcion":null,"completada":true,"vence_el":null,"creada_el":"2026-06-21T02:33:47+00:00"}}
```

---

## 2. Listar tareas — `GET /api/tareas` → **200 OK** (paginado)

```bash
curl http://127.0.0.1:8000/api/tareas -H "Accept: application/json"
```

```
HTTP 200
{
  "data": [
    {"id":1,"titulo":"Preparar laboratorio","descripcion":"Guia 10 API REST","completada":false,"vence_el":"2026-07-01","creada_el":"2026-06-21T02:33:47+00:00"},
    {"id":2,"titulo":"Segunda tarea","descripcion":null,"completada":true,"vence_el":null,"creada_el":"2026-06-21T02:33:47+00:00"}
  ],
  "links": {"first":".../api/tareas?page=1","last":".../api/tareas?page=1","prev":null,"next":null},
  "meta": {"current_page":1,"from":1,"last_page":1,"per_page":10,"to":2,"total":2}
}
```

---

## 3. Ver tarea — `GET /api/tareas/1` → **200 OK**

```
HTTP 200
{"data":{"id":1,"titulo":"Preparar laboratorio","descripcion":"Guia 10 API REST","completada":false,"vence_el":"2026-07-01","creada_el":"2026-06-21T02:33:47+00:00"}}
```

---

## 4. Recurso inexistente — `GET /api/tareas/999` → **404 Not Found**

```bash
curl http://127.0.0.1:8000/api/tareas/999 -H "Accept: application/json"
```

```
HTTP 404
{
  "message": "No query results for model [App\\Models\\Tarea] 999",
  "exception": "Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException"
}
```

El route-model binding genera el 404 automáticamente.

---

## 5. Validación fallida — `POST /api/tareas` sin `titulo` → **422 Unprocessable Entity**

```bash
curl -X POST http://127.0.0.1:8000/api/tareas -H "Accept: application/json" -d "descripcion=sin titulo"
```

```
HTTP 422
{"message":"The titulo field is required.","errors":{"titulo":["The titulo field is required."]}}
```

---

## 6. Actualizar tarea — `PUT /api/tareas/1` → **200 OK**

```bash
curl -X PUT http://127.0.0.1:8000/api/tareas/1 -H "Accept: application/json" \
  -d "titulo=Tarea actualizada" -d "completada=1"
```

```
HTTP 200
{"data":{"id":1,"titulo":"Tarea actualizada","descripcion":"Guia 10 API REST","completada":true,"vence_el":"2026-07-01","creada_el":"2026-06-21T02:33:47+00:00"}}
```

---

## 7. Eliminar tarea — `DELETE /api/tareas/2` → **204 No Content**

```bash
curl -X DELETE http://127.0.0.1:8000/api/tareas/2 -H "Accept: application/json"
```

```
HTTP 204
(sin cuerpo)
```

---

## Resumen del ciclo CRUD

| # | Operación            | Endpoint                 | Esperado | Obtenido |
|---|----------------------|--------------------------|----------|----------|
| 1 | Crear                | POST `/api/tareas`       | 201      | ✅ 201   |
| 2 | Listar (paginado)    | GET `/api/tareas`        | 200      | ✅ 200   |
| 3 | Ver                  | GET `/api/tareas/1`      | 200      | ✅ 200   |
| 4 | Ver inexistente      | GET `/api/tareas/999`    | 404      | ✅ 404   |
| 5 | Validación fallida   | POST `/api/tareas`       | 422      | ✅ 422   |
| 6 | Actualizar           | PUT `/api/tareas/1`      | 200      | ✅ 200   |
| 7 | Eliminar             | DELETE `/api/tareas/2`   | 204      | ✅ 204   |

> Para el entregable en PDF, exporta este documento (p. ej. `Imprimir → Guardar como PDF` desde el visor de Markdown, o adjunta capturas de Postman con estos mismos resultados).
