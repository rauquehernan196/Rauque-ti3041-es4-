# Registro de uso de IA

Registro de las consultas realizadas durante el desarrollo y pruebas de la API REST de **Osorno Herramientas** (endpoints de lectura, escritura, autenticación JWT y colección de pruebas), las respuestas obtenidas y las adaptaciones verificadas en el proyecto.

## Consultas y cambios

### 1. Endpoints de lectura: Serializer y vistas `GET` de listado y detalle (`etapa-1-lectura`)

- **Prompt:** «Como programador senior ayudame a añadir de serializadores y endpoints referente al listado y detalle de productos»
- **Resumen de la respuesta:** Propuso crear un `ModelSerializer` para el modelo `Producto`, implementar vistas genéricas de Django REST Framework solo para lectura (`ListAPIView` y `RetrieveAPIView`), registrar sus rutas JSON y agregar pruebas automatizadas.
- **Uso y adaptación:**
  - Se creó `Ferreteria/serializers.py` con `ProductoSerializer` (`fields = '__all__'`).
  - Se añadieron `ProductoListAPIView` (`generics.ListAPIView`) y `ProductoDetailAPIView` (`generics.RetrieveAPIView`) en `Ferreteria/views.py`.
  - Se registraron las rutas `api/productos/` (`name='api_productos'`) y `api/productos/<int:pk>/` (`name='api_producto_detalle'`) en `Ferreteria/urls.py`.
  - Se agregaron pruebas en `Ferreteria/tests.py` para validar el listado completo en JSON y el detalle existente (`200`) o inexistente (`404`).

### 2. Endpoints de escritura: creación, actualización y eliminación (`etapa-2-escritura`)

- **Prompt:** «Como programador senior ayudame a modificar la creacion, actualizacion y eliminacion para el programa ampliando las vistas de la api para habilitar operaciones de escritura»
- **Resumen de la modificación:** Se ampliaron las vistas de la API en `Ferreteria/views.py` para habilitar operaciones completas de escritura (`POST`, `PUT`, `PATCH` y `DELETE`) manteniendo las rutas y el serializador existentes.
- **Uso y adaptación:**
  - Se actualizó `ProductoListAPIView` de `generics.ListAPIView` a `generics.ListCreateAPIView`.
  - Se actualizó `ProductoDetailAPIView` de `generics.RetrieveAPIView` a `generics.RetrieveUpdateDestroyAPIView`.
  - Se amplió `ProductoApiTests` en `Ferreteria/tests.py` para verificar creación válida (`201`) e inválida (`400`), actualización parcial (`PATCH`) y completa (`PUT`), rechazo de datos inválidos (`400`) y eliminación (`204`).

### 3. Autenticación JWT y permisos de acceso (`etapa-3-jwt`)

- **Resumen de la modificación:** Se protegió la escritura de la API con tokens JWT mediante `rest_framework_simplejwt`, manteniendo pública la lectura (`GET`, `HEAD`, `OPTIONS`) y exigiendo usuario autenticado para crear, modificar o eliminar productos.
- **Uso y adaptación:**
  - En `config/settings.py` se incorporó `rest_framework_simplejwt.token_blacklist` en `INSTALLED_APPS`, se configuró `SIMPLE_JWT` (`ACCESS_TOKEN_LIFETIME` de 5 minutos, `REFRESH_TOKEN_LIFETIME` de 1 día, `ROTATE_REFRESH_TOKENS = True`, `BLACKLIST_AFTER_ROTATION = True` y `SIGNING_KEY` con `JWT_SIGNING_KEY` o `SECRET_KEY`), validando que `JWT_SIGNING_KEY` exista cuando `DEBUG` esté desactivado.
  - En `config/urls.py` se agregaron las rutas `api/token/` (`TokenObtainPairView`) y `api/token/refresh/` (`TokenRefreshView`).
  - En `Ferreteria/views.py` se creó `ProductoReadWritePermission` (`request.method in SAFE_METHODS or request.user.is_authenticated`) y se asignó a `ProductoListAPIView` y `ProductoDetailAPIView`.
  - Se añadieron pruebas en `Ferreteria/tests.py` para verificar que las lecturas siguen siendo públicas (`200`), las escrituras sin token o con token inválido devuelven `401`, y el flujo de obtención, rotación y blacklist del refresh token funciona para autenticar peticiones `POST`.

### 4. Generación de colección de pruebas y registro en `pruebas_api.md`

- **Prompt:** Solicitud para crear una colección de pruebas para la API que cubra listado, detalle existente e inexistente, creación válida e inválida, actualización, eliminación y escritura sin token; ejecutar cada prueba contra la API; registrar código esperado vs. obtenido en `pruebas_api.md`; y corregir la API o la prueba según corresponda.
- **Resumen de la respuesta:** Revisó la configuración de rutas, vistas, serializador y autenticación JWT del proyecto (`config/urls.py`, `Ferreteria/urls.py`, `Ferreteria/views.py`, `Ferreteria/serializers.py` y `Ferreteria/models.py`), diseñó una colección de 16 solicitudes organizadas en 4 carpetas y ejecutó todas las pruebas contra el servidor local de Django.
- **Uso y adaptación:**
  - Se cargaron los 40 productos del fixture `Ferreteria/fixtures/productos.json` en la base local `db.sqlite3` y se ejecutó la suite de pruebas de Django (`python manage.py test`, con 28/28 pruebas aprobadas).
  - Se creó `coleccion_pruebas_api.postman_collection.json` cubriendo lectura pública (`GET /api/productos/`, `GET /api/productos/1/`, `GET /api/productos/999999/`), escritura sin token y con token inválido (`401`), obtención y rotación de tokens JWT (`POST /api/token/`, `POST /api/token/refresh/`), y CRUD autenticado (`POST` válido `201` e inválido `400`, `PATCH` `200`, `PUT` `200`, `PATCH` inválido `400`, `DELETE` `204` y verificación posterior `404`).
  - Se ejecutaron las 16 solicitudes contra el servidor en vivo (`http://127.0.0.1:8000`) y se documentaron los códigos esperados vs. obtenidos (`16/16` aprobadas), junto con comandos `curl` equivalentes, en `pruebas_api.md`. No fue necesario modificar el código de la API.

### 5. Corrección de compatibilidad al importar la colección

- **Prompt:** Reporte del error al importar la colección generada (`199 x 14 / Could not import collection. Please try again.`), luego de ajustar las credenciales de la colección al usuario local `Jose`.
- **Resumen de la respuesta:** Identificó incompatibilidades frecuentes al importar en Postman (campos estándar de exportación como `"response": []`, `"options"` del cuerpo JSON y `"type": "text"` en cabeceras) y en Thunder Client (conversión de colecciones Postman con variables y scripts `pm.*`).
- **Uso y adaptación:**
  - Se actualizó `coleccion_pruebas_api.postman_collection.json` agregando `"response": []` en cada solicitud, `"type": "text"` en las cabeceras, `"options": { "raw": { "language": "json" } }` en los cuerpos JSON e `"id"` en los scripts de prueba, conservando las credenciales configuradas (`Jose` / `Admin123`).
  - Se generó además `coleccion_pruebas_api.thunder_client.json` en formato nativo de Thunder Client (`version: "1.1"`) con las mismas 16 pruebas y URLs directas a `http://127.0.0.1:8000`.
  - Se actualizó `pruebas_api.md` para referenciar ambos archivos, se validó la sintaxis JSON de ambas colecciones y se re-ejecutaron las 16 solicitudes contra el servidor en vivo usando el usuario `Jose` (`16/16` aprobadas).

## Reflexión sobre el proceso

En esta etapa la IA sirvió para estructurar la colección completa de pruebas, automatizar su ejecución contra la API real en funcionamiento. Aunque la colección inicial pasó todas las pruebas HTTP por consola, al intentar importarla en el cliente gráfico surgió un error de formato que requirió completar campos esperados por el esquema de exportación y entregar una versión nativa adicional para Thunder Client. Verificar tanto la ejecución real de los endpoints como la compatibilidad del archivo en la herramienta del cliente permitió dejar listas las colecciones.
