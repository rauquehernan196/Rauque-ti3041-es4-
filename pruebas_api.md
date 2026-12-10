# Pruebas de API REST — Osorno Herramientas

Registro de la ejecución de pruebas funcionales y de seguridad sobre la API REST de productos (`/api/productos/`, `/api/productos/<id>/`) y autenticación JWT (`/api/token/`, `/api/token/refresh/`).

## 1. Colección y entorno de ejecución

- **Archivos de colección:**
  - [`coleccion_pruebas_api.postman_collection.json`](coleccion_pruebas_api.postman_collection.json) (formato Postman Collection v2.1).
  - [`coleccion_pruebas_api.thunder_client.json`](coleccion_pruebas_api.thunder_client.json) (formato nativo de Thunder Client v1.1 para VS Code).
- **Servidor probado:** Django `runserver` en `http://127.0.0.1:8000`.
- **Datos iniciales en `db.sqlite3`:**
  - `python manage.py loaddata productos.json` (40 productos cargados).
  - Usuario de pruebas para JWT: `api-admin` (superusuario activo en la base local).
- **Variables de colección utilizadas:**
  - `base_url`: `http://127.0.0.1:8000`
  - `username`: `api-admin`
  - `password`: `ApiAdmin123!`
  - `existing_product_id`: `1` (actualizado dinámicamente desde el listado)
  - `created_product_id`: asignado al crear el producto de prueba (`41` durante esta ejecución)
  - `access_token` / `refresh_token`: obtenidos y rotados automáticamente en los scripts de prueba JWT.

---

## 2. Registro de resultados (Código esperado vs obtenido)

Todas las solicitudes de la colección se ejecutaron en secuencia contra el servidor en vivo (`http://127.0.0.1:8000`):

| # | Escenario | Prueba | Método y Endpoint | Token JWT | Código esperado | Código obtenido | Resultado | Respuesta observada (resumen) |
|---|---|---|---|---|---|---|---|---|
| 01.1 | Listado | Listado de productos | `GET /api/productos/` | No | `200` | `200` | Aprobada | Arreglo JSON con 40 productos (`id: 1`, `"Martillo de Uña 16 oz"`, etc.). |
| 01.2 | Detalle existente | Detalle de producto existente | `GET /api/productos/1/` | No | `200` | `200` | Aprobada | JSON del producto `id: 1` (`nombre`, `categoria`, `precio`, `stock`, `imagen`, `archivado`). |
| 01.3 | Detalle inexistente | Detalle de producto inexistente | `GET /api/productos/999999/` | No | `404` | `404` | Aprobada | `{"detail":"No Producto matches the given query."}` |
| 02.1 | Escritura sin token | Crear producto sin token | `POST /api/productos/` | No | `401` | `401` | Aprobada | `{"detail":"Authentication credentials were not provided."}` |
| 02.2 | Escritura sin token | Actualizar producto sin token | `PATCH /api/productos/1/` | No | `401` | `401` | Aprobada | `{"detail":"Authentication credentials were not provided."}` |
| 02.3 | Escritura sin token | Eliminar producto sin token | `DELETE /api/productos/1/` | No | `401` | `401` | Aprobada | `{"detail":"Authentication credentials were not provided."}` |
| 02.4 | Token inválido | Crear producto con token inválido | `POST /api/productos/` | Inválido | `401` | `401` | Aprobada | `{"detail":"Given token not valid for any token type","code":"token_not_valid",...}` |
| 03.1 | Autenticación | Obtener par de tokens JWT | `POST /api/token/` | Credenciales | `200` | `200` | Aprobada | Retorna tokens `access` y `refresh` válidos. |
| 03.2 | Autenticación | Refrescar token JWT | `POST /api/token/refresh/` | `refresh` | `200` | `200` | Aprobada | Retorna nuevo `access` y nuevo `refresh` rotado. |
| 04.1 | Creación válida | Crear producto con datos válidos | `POST /api/productos/` | Bearer válido | `201` | `201` | Aprobada | Producto creado con `id: 41`, `"Llave Torque Digital 1/2"`, `precio: 45990`, `stock: 7`. |
| 04.2 | Creación inválida | Crear con precio negativo y sin categoría | `POST /api/productos/` | Bearer válido | `400` | `400` | Aprobada | `{"categoria":["This field is required."],"precio":["Ensure this value is greater than or equal to 0."]}` |
| 04.3 | Actualización parcial | Actualizar precio y stock con PATCH | `PATCH /api/productos/41/` | Bearer válido | `200` | `200` | Aprobada | Retorna producto `41` actualizado (`precio: 49990`, `stock: 10`). |
| 04.4 | Actualización completa | Reemplazar producto con PUT | `PUT /api/productos/41/` | Bearer válido | `200` | `200` | Aprobada | Retorna producto `41` reemplazado (`"Llave Torque Digital Pro 1/2"`, `precio: 52990`). |
| 04.5 | Actualización inválida | Actualizar con precio negativo | `PATCH /api/productos/41/` | Bearer válido | `400` | `400` | Aprobada | `{"precio":["Ensure this value is greater than or equal to 0."]}` |
| 04.6 | Eliminación | Eliminar producto creado | `DELETE /api/productos/41/` | Bearer válido | `204` | `204` | Aprobada | Cuerpo vacío (`204 No Content`). |
| 04.7 | Verificación post-eliminación | Consultar producto eliminado | `GET /api/productos/41/` | No | `404` | `404` | Aprobada | `{"detail":"No Producto matches the given query."}` |

**Resumen de ejecución:** 16 de 16 solicitudes ejecutadas aprobaron (`16/16`), con coincidencia exacta entre el código HTTP esperado y el código obtenido.

---

## 3. Verificación adicional y correcciones

- **Revisión de la API:** No se detectaron fallos de enrutamiento, serialización, validación ni permisos en `Ferreteria/views.py`, `Ferreteria/serializers.py`, `Ferreteria/urls.py` o `config/urls.py`, por lo que no fue necesario modificar el código de la API ni ajustar los códigos esperados en la colección.
- **Suite automatizada de Django:** Se ejecutó `python manage.py test` obteniendo `Ran 28 tests in 95.360s - OK` (incluye `ProductoApiTests`).

---

## 4. Comandos `curl` equivalentes (referencia rápida)

Con el servidor corriendo (`python manage.py runserver`):

```bash
# 1. Listado (200)
curl -i http://127.0.0.1:8000/api/productos/

# 2. Detalle existente (200) e inexistente (404)
curl -i http://127.0.0.1:8000/api/productos/1/
curl -i http://127.0.0.1:8000/api/productos/999999/

# 3. Escritura sin token (401)
curl -i -X POST http://127.0.0.1:8000/api/productos/ \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Intento sin token","categoria":"Herramientas","precio":9990}'

# 4. Obtener token JWT (200)
curl -i -X POST http://127.0.0.1:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"api-admin","password":"ApiAdmin123!"}'

# 5. Creación válida (201) - reemplazar <ACCESS_TOKEN>
curl -i -X POST http://127.0.0.1:8000/api/productos/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -d '{"nombre":"Llave Torque Digital 1/2","categoria":"Herramientas Manuales","precio":45990,"stock":7,"archivado":false}'

# 6. Creación inválida (400)
curl -i -X POST http://127.0.0.1:8000/api/productos/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -d '{"nombre":"Producto Inválido","precio":-500}'

# 7. Actualización PATCH (200) - reemplazar <ID>
curl -i -X PATCH http://127.0.0.1:8000/api/productos/<ID>/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -d '{"precio":49990,"stock":10}'

# 8. Eliminación DELETE (204)
curl -i -X DELETE http://127.0.0.1:8000/api/productos/<ID>/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
