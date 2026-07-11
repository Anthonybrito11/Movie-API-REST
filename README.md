# Movie API REST

API REST sencilla para manejar una lista de peliculas. La hice para practicar Node.js, Express, rutas, controladores, middlewares y autenticacion con token.

La puedes usar localmente y probar los endpoints desde Postman, Insomnia o cualquier cliente HTTP.

## Como correr el proyecto

Primero instala las dependencias:

```sh
npm install
```

Luego levanta el servidor:

```sh
npm start
```

La API corre por defecto en:

```text
http://localhost:3002/api
```

## Endpoints principales

| Metodo | Endpoint | Descripcion |
| ------ | -------- | ----------- |
| GET | `/movies` | Lista todas las peliculas |
| GET | `/movies/:id` | Busca una pelicula por id |
| POST | `/movies` | Agrega una pelicula nueva |
| PUT | `/movies/:id` | Actualiza una pelicula |
| DELETE | `/movies/:id` | Elimina una pelicula |
| POST | `/register` | Genera un token de acceso |

## Registro y token

Para crear, actualizar o eliminar peliculas necesitas un token.

Primero registra un usuario con:

```http
POST http://localhost:3002/api/register
```

Ejemplo de body:

```json
{
  "email": "someone@gmail.com",
  "password": "mysupersecretpassword"
}
```

La respuesta devuelve un `accessToken`. Ese token se usa en el header:

```text
Authorization: Bearer TU_TOKEN_AQUI
```

## Crear una pelicula

```http
POST http://localhost:3002/api/movies
```

Body de ejemplo:

```json
{
  "title": "The Flash",
  "year": 2019,
  "genre": "Action",
  "director": "Anthony Brito",
  "rate": 5
}
```

## Filtros disponibles

Puedes filtrar peliculas usando query params:

```text
GET /movies?title=American
GET /movies?genre=Drama
GET /movies?year=2023
GET /movies?title=Equalizer&genre=Action
GET /movies?limit=5
```

Ejemplo completo:

```text
http://localhost:3002/api/movies?limit=5
```

## Tecnologias usadas

- Node.js
- Express
- JSON Web Token
- UUID
- JSON como almacenamiento local

## Nota

Este proyecto es una API de practica. No usa base de datos real; los datos se guardan en `data/info.json`.

## Licencia

MIT
