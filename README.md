# Contrato de Software — API Client "Unsplash Photo Metadata"

## 1. Objetivo del módulo

Este módulo es un **API client de CLI independiente**, parte de un sistema modular más
grande de ingest de metadatos de assets multimedia. Su única responsabilidad es:

> Dado el identificador (o URL) de una publicación de **Unsplash**, consultar la
> Unsplash API, obtener sus metadatos públicos y devolverlos en formato JSON
> normalizado, listo para ser insertado en la tabla `assets` (y, si corresponde,
> en `assets_history`) por el componente que orquesta la base de datos.

**Este API client NO escribe en la base de datos.** Solo lee de la API externa y
emite JSON. La persistencia (INSERT/UPDATE en SQLite, manejo de `assets_history`,
etc.) es responsabilidad de otro módulo del sistema. El API client no transforma 
valores semánticos, solo los reorganiza/extrae para encajar en el contrato de salida.

## 2. Alcance (scope)

- ✅ Lectura de metadatos públicos de **una foto** de Unsplash a partir de su ID.
- ✅ Soporte de **multi-ingest**: el API client puede recibir un array JSON con varios
  IDs/URLs y devolver un array de resultados (uno por recurso).
- ✅ Salida en JSON por `stdout`, errores y logs por `stderr`.
- ❌ No realiza búsquedas (`/search/photos`), no descarga imágenes binarias, no
  escribe/actualiza nada en Unsplash (no usa scopes de escritura).
- ❌ No maneja autenticación de usuario (OAuth de usuario final). Solo
  autenticación de aplicación (Client-ID / Access Key), que alcanza para
  endpoints públicos de lectura.

## 3. Proveedor externo: Unsplash API

### 3.1 Autenticación

- Tipo: **Public Authentication** (no requiere login de usuario).
- Se envía el Access Key de la aplicación de dos formas posibles (se eligirá una
  y se documentará en config):
  - Header: `Authorization: Client-ID <ACCESS_KEY>`
  - Query param: `?client_id=<ACCESS_KEY>`
- El Access Key se obtiene registrando una app en
  `https://unsplash.com/oauth/applications`. En modo demo: **50 requests/hora**.
  Para producción real habría que aplicar (`5000 req/hora`), pero para este TP
  el modo demo es suficiente.
- El Access Key **no se hardcodea**: se provee vía variable de entorno
  (`UNSPLASH_ACCESS_KEY`) o archivo de configuración fuera del repo.

### 3.2 Endpoint utilizado

```
GET https://api.unsplash.com/photos/:id
Accept-Version: v1
```

- `:id` es el identificador de la foto (ej: `tn2rBnvIl9I`), que se extrae de URLs
  de Unsplash con el formato:
  `https://unsplash.com/es/fotos/<slug-descriptivo>-<id>`
  o
  `https://unsplash.com/photos/<id>`

  > El API client debe poder aceptar **tanto el ID puro como una URL completa**, y
  > extraer el ID parseando el último segmento separado por `-` (los IDs de
  > Unsplash tienen formato fijo: 11 caracteres alfanuméricos con `_`/`-`).

### 3.3 Rate limiting y errores

La API devuelve headers `X-Ratelimit-Limit` / `X-Ratelimit-Remaining`. El API client
debe:
- Verificar código de respuesta HTTP antes de parsear.
- Mapear códigos de error relevantes:
  - `401 Unauthorized` → Access Key inválida/faltante.
  - `404 Not Found` → el recurso (foto) no existe o fue eliminado.
  - `403 Forbidden` → operación no permitida con la key actual.
  - `5xx` → error del lado de Unsplash, reintentable.
- Cuando `X-Ratelimit-Remaining` llega a 0, el API client debe abortar con un error
  específico (rate limit alcanzado) en lugar de reintentar indefinidamente.

### 3.4 Atribución (guideline de Unsplash)

Aunque este API client solo persiste metadatos (no muestra las imágenes al usuario
final), se documenta para que el sistema consumidor lo respete: toda vez que se
**muestre** una foto obtenida vía la API, la aplicación debe atribuir al
fotógrafo y a Unsplash, y usar las URLs de `urls.*` (hotlinking obligatorio). Si
en algún momento se implementa un "download" real, debe golpearse
`GET /photos/:id/download` para registrar la descarga ante Unsplash.

## 4. Contrato de entrada (CLI)

### 4.1 Invocación

```bash
unsplash_ingest --input <archivo.json>
# o vía stdin:
cat input.json | unsplash_ingest
```

### 4.2 Formato del JSON de entrada

Soporta un único objeto o un array (multi-ingest):

```json
[
  { "provider": "unsplash", "resource": "tn2rBnvIl9I" },
  { "provider": "unsplash", "resource": "https://unsplash.com/es/fotos/castillo-de-hormigon-blanco-en-campo-verde-tn2rBnvIl9I" }
]
```

| Campo      | Tipo   | Obligatorio | Descripción                                      |
|------------|--------|-------------|---------------------------------------------------|
| `provider` | string | sí          | Debe ser `"unsplash"` (permite extender a futuro) |
| `resource` | string | sí          | ID de la foto o URL completa de Unsplash          |

> El campo `provider` está pensado para que este mismo formato de ingest pueda
> ser reusado por otros API clients (Pexels, Pixabay, etc.) del sistema más grande,
> sin cambiar el contrato general de entrada/salida.

## 5. Contrato de salida (mapeo a la tabla `assets`)

Por cada recurso de entrada, el API client emite **un objeto JSON** con esta forma
(coincide 1 a 1 con las columnas no autogeneradas de `assets`):

```json
{
  "asset_uri": "https://unsplash.com/photos/tn2rBnvIl9I",
  "title": "White concrete castle on green field",
  "entity": "photo",
  "provider": "unsplash",
  "meta_payload": { ... }
}
```

| Campo `assets`  | Origen en la respuesta de Unsplash                                                                | Notas |
|-----------------|-----------------------------------------------------------------------------------------------------|-------|
| `asset_uri`     | `links.html` (ej: `https://unsplash.com/photos/<id>`)                                               | Es la URL canónica y estable del recurso → cumple `UNIQUE NOT NULL`. |
| `title`         | `alt_description` (fallback a `description`, y si ambos son `null`, `"untitled-<id>"`)              | Es el "nombre bonito"; Unsplash no tiene un campo `title` propio. **A confirmar con el profesor.** |
| `entity`        | constante `"photo"`                                                                                  | Tipo de recurso. Si más adelante se ingestan videos/colecciones, este valor cambia. |
| `provider`      | constante `"unsplash"`                                                                               | |
| `meta_payload`  | objeto JSON con el resto de los metadatos relevantes (ver 5.1)                                       | Polimórfico, específico de Unsplash. |

`id`, `created_at` y `updated_at` de la tabla `assets` **no son generados por
este API client**: son autogenerados/gestionados por el módulo de persistencia
(autoincrement y timestamps de la DB local, no confundir con los `created_at` /
`updated_at` que vienen *dentro* de `meta_payload`, que son del lado de
Unsplash).

### 5.1 Contenido propuesto de `meta_payload`

Extraído directamente de la respuesta de `GET /photos/:id`, sin transformar
valores:

```json
{
  "id": "tn2rBnvIl9I",
  "created_at": "2016-05-03T11:00:28-04:00",
  "updated_at": "2016-07-10T11:00:01-05:00",
  "width": 2448,
  "height": 3264,
  "color": "#6E633A",
  "blur_hash": "LFC$yHwc8^$yIAS$%M%00KxukYIp",
  "downloads": 1345,
  "description": "...",
  "alt_description": "...",
  "exif": {
    "make": "Canon",
    "model": "Canon EOS 40D",
    "exposure_time": "0.0111",
    "aperture": "4.97",
    "focal_length": "37",
    "iso": 100
  },
  "location": {
    "city": "Montreal",
    "country": "Canada",
    "position": { "latitude": 45.473298, "longitude": -73.638488 }
  },
  "tags": ["man", "drinking", "coffee"],
  "urls": {
    "raw": "...",
    "full": "...",
    "regular": "...",
    "small": "...",
    "thumb": "..."
  },
  "user": {
    "id": "QPxL2MGqfrw",
    "username": "exampleuser",
    "name": "Joe Example",
    "portfolio_url": "https://example.com/",
    "profile_url": "https://unsplash.com/exampleuser"
  },
  "links": {
    "html": "https://unsplash.com/photos/tn2rBnvIl9I",
    "download": "https://unsplash.com/photos/tn2rBnvIl9I/download",
    "download_location": "https://api.unsplash.com/photos/tn2rBnvIl9I/download"
  }
}
```

Justificación de la selección: son los campos que la documentación oficial de
Unsplash expone para `GET /photos/:id` y que tienen valor de "metadato"
(fecha, dimensiones, autor, ubicación, EXIF de cámara, tags, URLs de imagen y
de atribución). Se descartan campos volátiles/estadísticos que cambian
constantemente (`current_user_collections`, estadísticas históricas de
views/downloads vía `/statistics`), ya que no aportan a un metadato "estable"
de catalogación y generarían updates innecesarios.

## 6. Manejo de errores e historial

- Si la consulta a Unsplash falla (404, 401, rate limit, red caída), el API client
  emite a `stderr` un JSON de error con `resource`, `provider`, `error_code` y
  `message`, y termina con exit code distinto de 0. **No emite ningún objeto
  parcial a `stdout`** para ese recurso.
- El API client **no decide** si algo va a `assets` o `assets_history`; eso lo
  resuelve el módulo de persistencia (ej.: si `asset_uri` ya existe, mueve el
  estado anterior a `assets_history.history_payload` como snapshot completo
  antes de actualizar `assets`). El API client solo garantiza que el JSON de salida
  sea un **snapshot fiel y completo** del recurso en el momento de la consulta.

## 7. Tecnologías

- **Prototipo**: Python.
  - Cliente HTTP: `requests`.
  - Parsing/serialización JSON: `json` (built-in).
  - Objetivo del prototipo: validar rápidamente el contrato de entrada/salida,
    el mapeo de campos de la sección 5 y los distintos casos de error (404,
    401, rate limit) contra la API real, antes de portar a C.

- **Implementación final**: C.
  - Cliente HTTP: `libcurl` (manejo de requests GET, headers de autenticación
    `Authorization: Client-ID <ACCESS_KEY>`, y lectura de headers de respuesta
    como `X-Ratelimit-Remaining`).
  - Parsing/serialización JSON: `cJSON` o `json-c` — justamente la elección de
    JSON como formato de ingest/egress está pensada para aprovechar estas
    librerías maduras de C y facilitar el multi-ingest (parsear un array de
    objetos de entrada y generar un array de objetos de salida).
  - TLS: provisto por `libcurl` (vía OpenSSL/GnuTLS según la distro), sin
    código adicional más allá de habilitar HTTPS en las opciones de curl.
  - Build: `Makefile` simple, linkeando `-lcurl` y `-lcjson` (o el nombre que
    corresponda según la librería JSON elegida).

## 8. Puntos abiertos para validar con el profesor

1. **Definición de `title`**: ¿usar `alt_description`, `description`, o algún
   otro criterio cuando ambos son `null`?
2. **Valor de `entity`**: ¿`"photo"`, `"image"`, `"wallpaper"`? ¿Hay un
   vocabulario controlado definido por la cátedra para esta columna?
3. **Alcance de `meta_payload`**: ¿conviene incluir el objeto `user` completo
   (autor) o solo `username`/`name`/link de perfil, dado que es información que
   podría considerarse "del proveedor" y no del asset en sí?
4. **Múltiples tamaños de imagen** (`urls.*`): ¿se guardan todas las variantes
   o solo `raw`/`full`, dejando que el consumidor construya las demás vía
   parámetros de Imgix (`w`, `h`, `fit`, etc.)?
5. **Formato exacto del JSON de error** y códigos de salida esperados por el
   sistema orquestador (para estandarizar entre todos los API clients del curso).