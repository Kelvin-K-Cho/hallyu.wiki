---
# Hallyu Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/homepage`
+ `/users/:userId`
+ `/stations/new`
+ `/stations/:stationId/edit`

---

## API Endpoints

### `HTML`
+ `GET / StaticPagesController#root`

### `users`
+ `GET /api/users`
+ `POST /api/users`

### `session`
+ `POST /api/session`
+ `DELETE /api/session`

### `stations`
+ `GET /api/stations`
+ `GET /api/stations/:id`
+ `POST /api/stations`
+ `PATCH /api/stations/:id`
+ `DELETE /api/stations/:id`

### `likes`
+ `POST /api/likes`
+ `DELETE /api/likes`

### `dislikes`
+ `POST /api/likes`
+ `DELETE /api/likes`