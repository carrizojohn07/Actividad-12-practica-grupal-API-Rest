# Actividad 12 - Agenda de Tareas (API REST con Node.js, Express y MySQL)

CRUD de **Agenda de Tareas** con búsqueda por **tarea** o **tipo**. Las imágenes se guardan en **imgBB**.

## Estructura

```
index.js              servidor Express + rutas de la API
config/conexion.js    pool de conexiones a MySQL
db/agenda_tareas.sql  crea la base y la tabla (importar en phpMyAdmin)
public/               front-end (HTML, CSS, JS) servido por Express
.env.example          modelo de variables de entorno
```

## Rutas de la API

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/tareas` | lista todas las tareas |
| GET | `/tareas/buscar?tarea=&tipo=&fecha=&id=&ubicacion=` | busca por cualquier combinación de filtros |
| GET | `/tareas/:id` | trae una tarea |
| POST | `/tareas` | crea una tarea |
| PUT | `/tareas/:id` | modifica una tarea |
| DELETE | `/tareas/:id` | elimina una tarea |
| GET | `/api/config` | entrega la API key de imgBB desde el `.env` |

## Cómo correrlo en local

1. Iniciar Apache y MySQL en XAMPP e importar `db/agenda_tareas.sql` en phpMyAdmin.
2. Copiar `.env.example` como `.env` y completar los datos (sobre todo `IMGBB_API_KEY`).
3. `npm install`
4. `npm run dev` y abrir http://localhost:3000

Todas las peticiones del front usan `async/await` con `try/catch`.
