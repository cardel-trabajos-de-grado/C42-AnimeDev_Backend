# AnimeDev Backend

Versión anterior de la API de AnimeDev: un servicio en NestJS que consulta Jikan v4 y entrega los datos de anime en un formato estable para la aplicación Android.

| | |
|---|---|
| Trabajo de grado | AnimeDev: aplicación móvil para recomendación adaptativa de anime, trivias y fichas culturales |
| Autor | Daniel José Cuestas Parada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y escuela | Universidad del Valle, sede Tuluá. Escuela de Ingeniería de Sistemas y Computación |
| Año | 2026 |
| Repositorios del trabajo | [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0) (aplicación Android), [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend) (API y recomendador), [C42-AnimeDev](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev) (primera versión de la aplicación) y [C42-AnimeDev_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev_Backend) (versión anterior de la API) |
| Repositorio original | [dancuest/AnimeDev_Backend](https://github.com/dancuest/AnimeDev_Backend) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C42-animedev-web/ |

## De qué trata

AnimeDev es una aplicación móvil que recomienda anime según las preferencias y el uso de cada persona, con trivias y fichas culturales. Este repositorio reúne el trabajo sobre el servidor entre febrero y mayo de 2026. La versión con los cambios más recientes está en la rama `develop` de [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend), donde se explican el recomendador y sus resultados.

## Cómo funciona

En `main`, el servicio recibe la petición, consulta Jikan, convierte la respuesta y la guarda en caché. No usa base de datos ni autenticación.

| Ruta | Respuesta |
|---|---|
| `GET /health` | Estado del servicio |
| `GET /anime/top?limit=10` | Anime mejor clasificado |
| `GET /anime/search?q=naruto&limit=10` | Búsqueda por texto, con datos de paginación |
| `GET /anime/hero` | Un título al azar entre los diez primeros |
| `GET /anime/by-genre/:genreId?limit=10` | Anime de un género |
| `GET /anime/:id` | Datos de un anime |
| `GET /anime/:id/detail` | Lo anterior, notas culturales y enlaces a videos |
| `GET /genres?includeAdult=false` | Géneros, con opción de excluir los de contenido adulto |

Las respuestas siguen esta forma; `meta` solo aparece en los listados:

```json
{
  "data": "...",
  "meta": "..."
}
```

Algunos campos tienen reglas propias:

- No se exponen episodios ni listas de capítulos, solo `totalEpisodes` si está disponible.
- `mangaPlusUrl` apunta a una búsqueda en MangaPlus con el título del anime.
- La duración por episodio se clasifica en corta (hasta 15 minutos), media (hasta 35) o larga.
- Los fallos de Jikan se devuelven con un formato común que incluye el identificador de la petición.

### Otras ramas

`develop` y `feat/loguin` añaden PostgreSQL con Prisma, cuentas de usuario, registro de interacciones y una versión del recomendador. `feat/loguin` es la más avanzada e incluye el banco de preguntas de trivia.

## Tecnologías

NestJS 11, TypeScript, Axios, cache-manager, class-validator y Swagger.

## Estructura del repositorio

- `src/anime/`: rutas, servicio, conversión de datos y tipos de Jikan.
- `src/health/`: estado del servicio.
- `src/common/`: identificador de petición.
- `config/`: variables de entorno y su validación.
- `animedev-backend.postman_collection.json`: colección de Postman.

## Cómo ejecutarlo

Los pasos salen del código y del README original, y no se volvieron a probar. Se necesita Node.js 18 o superior, npm y acceso a internet.

```bash
npm install
cp .env.example .env
npm run start:dev
```

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `PORT` | Puerto HTTP | `3000` |
| `JIKAN_BASE_URL` | Dirección de Jikan v4 | `https://api.jikan.moe/v4` |
| `CACHE_TTL_SECONDS` | Caché general, en segundos | `600` |
| `SHORT_CACHE_TTL_SECONDS` | Caché de clasificación, destacado y géneros, en segundos | `60` |

Swagger queda en `http://localhost:3000/docs`. Para comprobar el servicio:

```bash
curl http://localhost:3000/health
curl "http://localhost:3000/anime/search?q=naruto&limit=10"
```

## Limitaciones

- En `main`, las notas culturales se arman con plantillas a partir del año, la temporada, el estudio y los géneros. Los enlaces a videos son búsquedas de YouTube.
- La colección de Postman no cubre las rutas `hero` y `by-genre`.
- El proyecto no tiene pruebas automatizadas configuradas.

## Licencia

`package.json` declara licencia MIT. No hay archivo `LICENSE`.
