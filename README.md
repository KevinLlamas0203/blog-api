# Blog API

API REST para un blog, construida con **Laravel 13** y autenticación por tokens con **Laravel Sanctum**.
Cada usuario se registra, inicia sesión y administra **únicamente sus propias publicaciones** (crear, listar, ver, editar y eliminar).

Proyecto de la materia *Desarrollo Backend con Frameworks Modernos 2026*.

---

## Tabla de contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración de la base de datos](#configuración-de-la-base-de-datos)
- [Ejecutar el servidor](#ejecutar-el-servidor)
- [Uso de la API](#uso-de-la-api)
  - [Encabezados](#encabezados)
  - [Endpoints](#endpoints)
  - [Autenticación](#autenticación)
  - [Publicaciones (posts)](#publicaciones-posts)
  - [Reglas de validación](#reglas-de-validación)
  - [Códigos de respuesta y errores](#códigos-de-respuesta-y-errores)
- [Modelo de datos](#modelo-de-datos)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Pruebas](#pruebas)
- [Comandos útiles](#comandos-útiles)
- [Autor](#autor)

---

## Características

- Registro e inicio de sesión de usuarios con emisión de **tokens de acceso personales** (Sanctum).
- Cierre de sesión que **revoca solo el token** usado en la petición (las demás sesiones siguen activas).
- **CRUD completo de publicaciones** mediante `apiResource`.
- **Aislamiento por usuario**: un usuario no puede ver, editar ni borrar publicaciones de otro (responde `403`).
- **Paginación** del listado (15 publicaciones por página, ordenadas de la más reciente a la más antigua).
- Validación con **Form Requests** (`StorePostRequest`, `UpdatePostRequest`).
- Respuestas uniformes con **API Resources** (`PostResource`).
- **Limitación de intentos** de inicio de sesión: máximo 5 por minuto.
- Todos los errores bajo `/api/*` se devuelven en **JSON**.

## Tecnologías

| Componente      | Versión          |
|-----------------|------------------|
| PHP             | 8.3 o superior   |
| Laravel         | 13.x             |
| Laravel Sanctum | 4.x              |
| Base de datos   | PostgreSQL (recomendado); también funciona con MySQL o SQLite |
| PHPUnit         | 12.x             |

## Requisitos

Antes de empezar, instala lo siguiente:

- **PHP 8.3+** con las extensiones `pdo`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `fileinfo` y el driver de tu base de datos (`pdo_pgsql` para PostgreSQL).
- **Composer 2.x**
- **PostgreSQL 14+** (o el motor que prefieras)
- **Git**
- Un cliente HTTP para probar la API: [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/), la extensión *Thunder Client* de VS Code o `curl`.

Comprueba las versiones:

```bash
php -v
composer -V
psql --version
```

## Instalación

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/KevinLlamas0203/blog-api.git
   cd blog-api
   ```

2. **Instala las dependencias de PHP**

   ```bash
   composer install
   ```

3. **Crea el archivo de entorno**

   ```bash
   # Linux / macOS / Git Bash
   cp .env.example .env

   # Windows (PowerShell)
   copy .env.example .env
   ```

4. **Genera la clave de la aplicación**

   ```bash
   php artisan key:generate
   ```

5. **Configura la base de datos** (ver la siguiente sección).

6. **Ejecuta las migraciones**

   ```bash
   php artisan migrate
   ```

   Esto crea las tablas `users`, `posts`, `personal_access_tokens`, `cache`, `jobs` y `sessions`.

7. **(Opcional) Carga datos de prueba**

   ```bash
   php artisan db:seed
   ```

   Crea el usuario `test@example.com` con la contraseña `password`.

## Configuración de la base de datos

Por defecto, `.env.example` usa SQLite. Para usar **PostgreSQL**, edita el archivo `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=blog_api
DB_USERNAME=postgres
DB_PASSWORD=tu_contraseña
```

Después crea la base de datos:

```bash
psql -U postgres -c "CREATE DATABASE blog_api;"
```

> **MySQL:** usa `DB_CONNECTION=mysql`, `DB_PORT=3306` y crea la base con `CREATE DATABASE blog_api;`.
>
> **SQLite:** deja `DB_CONNECTION=sqlite` y crea el archivo vacío `database/database.sqlite`.

## Ejecutar el servidor

```bash
php artisan serve
```

La API queda disponible en **http://127.0.0.1:8000/api**.

Para comprobar que la aplicación está arriba, visita `http://127.0.0.1:8000/up` (devuelve `200`).

---

## Uso de la API

### Encabezados

Envía estos encabezados en **todas** las peticiones:

```http
Accept: application/json
Content-Type: application/json
```

Y en las rutas protegidas agrega el token obtenido al registrarte o iniciar sesión:

```http
Authorization: Bearer <tu_token>
```

### Endpoints

| Método      | Ruta               | Protegida | Descripción                                    |
|-------------|--------------------|:---------:|------------------------------------------------|
| `POST`      | `/api/register`    | No        | Registra un usuario y devuelve un token        |
| `POST`      | `/api/login`       | No        | Inicia sesión y devuelve un token (máx. 5/min) |
| `POST`      | `/api/logout`      | Sí        | Revoca el token actual                         |
| `GET`       | `/api/user`        | Sí        | Devuelve el usuario autenticado                |
| `GET`       | `/api/posts`       | Sí        | Lista paginada de tus publicaciones            |
| `POST`      | `/api/posts`       | Sí        | Crea una publicación                           |
| `GET`       | `/api/posts/{id}`  | Sí        | Muestra una publicación                        |
| `PUT/PATCH` | `/api/posts/{id}`  | Sí        | Actualiza una publicación                      |
| `DELETE`    | `/api/posts/{id}`  | Sí        | Elimina una publicación                        |

Puedes ver todas las rutas registradas con:

```bash
php artisan route:list --path=api
```

> **Nota para Windows:** en PowerShell, `curl` es un alias de otro comando. Usa `curl.exe` o ejecuta los ejemplos desde Git Bash.

### Autenticación

#### Registrar un usuario

```bash
curl -X POST http://127.0.0.1:8000/api/register \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"name":"Kevin","email":"kevin@example.com","password":"password123"}'
```

Respuesta `201 Created`:

```json
{
  "user": {
    "name": "Kevin",
    "email": "kevin@example.com",
    "updated_at": "2026-11-30T18:00:00.000000Z",
    "created_at": "2026-11-30T18:00:00.000000Z",
    "id": 1
  },
  "token": "1|Xk3e9...tokenEnTextoPlano"
}
```

Guarda el valor de `token`: lo necesitarás para las rutas protegidas.

#### Iniciar sesión

```bash
curl -X POST http://127.0.0.1:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"kevin@example.com","password":"password123"}'
```

Respuesta `200 OK` con la misma forma que el registro (`user` y `token`). Cada inicio de sesión genera un token nuevo.

Si las credenciales son incorrectas, responde `422`:

```json
{
  "message": "The provided credentials are incorrect.",
  "errors": {
    "email": ["The provided credentials are incorrect."]
  }
}
```

Después de 5 intentos en un minuto, responde `429 Too Many Requests`.

#### Usuario autenticado

```bash
curl http://127.0.0.1:8000/api/user \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <tu_token>"
```

#### Cerrar sesión

```bash
curl -X POST http://127.0.0.1:8000/api/logout \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <tu_token>"
```

Respuesta `200 OK`:

```json
{ "message": "Logged out." }
```

Solo se revoca el token enviado. Los tokens de otros dispositivos siguen siendo válidos.

### Publicaciones (posts)

Todas las rutas de publicaciones requieren el encabezado `Authorization: Bearer <tu_token>`.

#### Crear una publicación

```bash
curl -X POST http://127.0.0.1:8000/api/posts \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <tu_token>" \
  -d '{"title":"Mi primer post","content":"Contenido de la publicación","is_published":true}'
```

Respuesta `201 Created`:

```json
{
  "data": {
    "id": 1,
    "title": "Mi primer post",
    "content": "Contenido de la publicación",
    "is_published": true,
    "created_at": "2026-11-30T18:05:00+00:00",
    "updated_at": "2026-11-30T18:05:00+00:00"
  }
}
```

Si no envías `is_published`, la publicación se crea como borrador (`false`).

#### Listar mis publicaciones

```bash
curl "http://127.0.0.1:8000/api/posts?page=1" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <tu_token>"
```

Respuesta `200 OK` paginada (15 por página, la más reciente primero):

```json
{
  "data": [
    {
      "id": 1,
      "title": "Mi primer post",
      "content": "Contenido de la publicación",
      "is_published": true,
      "created_at": "2026-11-30T18:05:00+00:00",
      "updated_at": "2026-11-30T18:05:00+00:00"
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/posts?page=1",
    "last": "http://127.0.0.1:8000/api/posts?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

Usa `?page=2`, `?page=3`, etc. para navegar entre páginas.

#### Ver una publicación

```bash
curl http://127.0.0.1:8000/api/posts/1 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <tu_token>"
```

#### Actualizar una publicación

```bash
curl -X PUT http://127.0.0.1:8000/api/posts/1 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <tu_token>" \
  -d '{"title":"Título editado","content":"Nuevo contenido","is_published":false}'
```

> `title` y `content` son obligatorios también al actualizar, tanto con `PUT` como con `PATCH`.

#### Eliminar una publicación

```bash
curl -X DELETE http://127.0.0.1:8000/api/posts/1 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <tu_token>"
```

Respuesta `204 No Content`.

### Reglas de validación

**Registro (`POST /api/register`)**

| Campo      | Reglas                                  |
|------------|-----------------------------------------|
| `name`     | obligatorio, texto, máximo 255          |
| `email`    | obligatorio, email válido, único        |
| `password` | obligatorio, texto, mínimo 8 caracteres |

**Inicio de sesión (`POST /api/login`)**

| Campo      | Reglas                     |
|------------|----------------------------|
| `email`    | obligatorio, email válido  |
| `password` | obligatorio                |

**Publicaciones (`POST` y `PUT/PATCH /api/posts`)**

| Campo          | Reglas                          |
|----------------|---------------------------------|
| `title`        | obligatorio, texto, máximo 255  |
| `content`      | obligatorio, texto              |
| `is_published` | opcional, booleano              |

La contraseña se guarda cifrada automáticamente gracias al *cast* `hashed` del modelo `User`.

### Códigos de respuesta y errores

| Código | Significado                                                        |
|--------|--------------------------------------------------------------------|
| `200`  | Petición correcta                                                  |
| `201`  | Recurso creado (registro o publicación)                            |
| `204`  | Publicación eliminada                                              |
| `401`  | Falta el token o es inválido (`{"message": "Unauthenticated."}`)   |
| `403`  | La publicación pertenece a otro usuario                            |
| `404`  | La publicación no existe                                           |
| `422`  | Error de validación (incluye el objeto `errors` por campo)         |
| `429`  | Demasiados intentos de inicio de sesión                            |

Ejemplo de error de validación (`422`):

```json
{
  "message": "The title field is required.",
  "errors": {
    "title": ["The title field is required."]
  }
}
```

---

## Modelo de datos

```
users 1 ──── * posts
```

**Tabla `posts`**

| Columna        | Tipo        | Detalles                                         |
|----------------|-------------|--------------------------------------------------|
| `id`           | bigint      | Llave primaria                                   |
| `user_id`      | bigint      | FK a `users.id`, se elimina en cascada           |
| `title`        | varchar     |                                                  |
| `content`      | text        |                                                  |
| `is_published` | boolean     | Por defecto `false`                              |
| `created_at`   | timestamp   |                                                  |
| `updated_at`   | timestamp   |                                                  |

Índice compuesto en `(user_id, is_published)`.

**Tabla `personal_access_tokens`** (Sanctum): guarda los tokens emitidos. Los tokens **no expiran** por defecto; para darles caducidad, ajusta `expiration` (en minutos) en `config/sanctum.php`.

## Estructura del proyecto

```
blog-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/
│   │   │   ├── AuthController.php      # register, login, logout
│   │   │   └── PostController.php      # CRUD de publicaciones
│   │   ├── Requests/
│   │   │   ├── StorePostRequest.php    # Validación al crear
│   │   │   └── UpdatePostRequest.php   # Validación al actualizar
│   │   └── Resources/
│   │       └── PostResource.php        # Formato JSON de una publicación
│   └── Models/
│       ├── Post.php
│       └── User.php                    # HasApiTokens + relación posts()
├── bootstrap/app.php                   # Rutas y errores JSON para /api/*
├── config/sanctum.php
├── database/
│   ├── migrations/                     # users, posts, personal_access_tokens...
│   └── seeders/DatabaseSeeder.php
├── routes/api.php                      # Definición de endpoints
└── tests/Feature/PostApiTest.php
```

## Pruebas

Las pruebas usan SQLite en memoria (configurado en `phpunit.xml`), por lo que PHP necesita la extensión `pdo_sqlite`.

El archivo `tests/Feature/PostApiTest.php` está escrito con la sintaxis de [Pest](https://pestphp.com/) (`it(...)`). Para ejecutarlo, instala Pest:

```bash
composer require pestphp/pest pestphp/pest-plugin-laravel --dev --with-all-dependencies
```

Y después corre:

```bash
php artisan test
```

Las pruebas cubren:

- Rechazo de peticiones sin autenticar (`401`).
- Creación de una publicación por el usuario autenticado (`201`).
- Bloqueo del acceso a publicaciones de otro usuario (`403`).

## Comandos útiles

| Comando                                 | Descripción                                   |
|-----------------------------------------|-----------------------------------------------|
| `php artisan serve`                     | Inicia el servidor de desarrollo              |
| `php artisan migrate`                   | Ejecuta las migraciones                       |
| `php artisan migrate:fresh --seed`      | Recrea la base de datos y carga datos de prueba |
| `php artisan route:list --path=api`     | Lista las rutas de la API                     |
| `php artisan tinker`                    | Consola interactiva de Laravel                |
| `php artisan test`                      | Ejecuta las pruebas                           |
| `./vendor/bin/pint`                     | Formatea el código (Laravel Pint)             |

## Autor

**Kevin Llamas** — [github.com/KevinLlamas0203](https://github.com/KevinLlamas0203)

Proyecto académico con fines educativos.
