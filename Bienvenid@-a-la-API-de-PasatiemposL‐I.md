# 🕵🏻 Wiki - PasatiemposL-I

Guía completa para **descargar, instalar y ejecutar** la **API PasatiemposL-I** en tu máquina local.

## 🚀 Requisitos previos

- **Node.js** v18 o superior ([📥 Descargar](https://nodejs.org/))
- **Git** instalado ([📥 Descargar](https://git-scm.com/))
- **Navegador web** moderno
- **Terminal** CMD/PowerShell
- **Postman** ([📥 Descargar](https://www.postman.com/downloads/))
- **Docker Desktop** ([📥 Descargar] (https://www.docker.com/get-started/))
- Si se quiere puedes instalar **DBeaver** para comprobar que la base de datos funciona correctamente ([📥 Descargar](https://dbeaver.io/))

## 🔧 Ejecutar Backend API
### 📥 Paso 1: Clonar el repositorio
- Abre tu **terminal** favorita y navega a la carpeta donde quieres guardar la API: **cd (ruta de tu ordenador)**
- En <> Code, selecciona la opción **HTTPS* para clonar usando la URL de la web
- En la **terminal** usa la instrucción **git clone (URL copiada)**
- Una vez hecha la copia en tu máquina local escribe **cd (nueva carpeta clonada)**

### 🛠️ Paso 2: Instalar e Iniciar la API
#### Es necesario hacer un duplicado de los ficheros .env.sample y config.sample.yaml y llamarlos .env y config.local.yaml
- En .env el **MARIADB_PORT** es 3306 y **MARIADB_DATABASE** es hobbies
```bash
MARIADB_USER=<MARIADB_USER>
MARIADB_PASSWORD=<MARIADB_PASSWORD>
MARIADB_DATABASE=hobbies
MARIADB_PORT=3306
MARIADB_ROOT_PASSWORD=<MARIADB_ROOT_PASSWORD>
```

- En config.local.yaml en db **host** es localhost, **port** es 3306 y **database** es hobbies. En service **port** es 8080
```bash
db:
  host: localhost
  port: <port name>
  user: <user>
  password: <password>
  database: hobbies

service:
  port: 3306

service:
  port: 8080
```
El resto de valores colocas los que tu deseas **siempre y cuando coincidan en ambos ficheros.** Dentro de tu editor de código favorito abre una terminal nueva y ejecuta estos comandos **UNA VEZ**:

💡 Nota: Si se abre con PowerShell y da error de ejecución, escribe `cmd` para abrir una terminal CMD.

```bash
docker-compose -f docker-compose.dev.yaml up -d
```

```bash
npm install
```
💡 Nota: Los paquetes globales se instalan solo una vez por máquina.

```bash
npm start   
```
💡 Nota: La terminal mostrará "Iniciando el backend en el puerto 8080".

### 🛠️ Paso 3: Probar la API con POSTMAN
Para comprobar que la API esta bien conectaday lee la base de datos sigue los siguientes pasos:
- **Abre Postman** y crea una nueva colección.
- **Importa los archivos** `movie.postman_collection.json` y `hobbies_boardgames.postman_collection.json` del repositorio: File → Import → Selecciona ambos archivos.

#### **🎯 Requests de la API**

#### **💬 Crud boardgame**

| Método | URL | Descripción | Ejemplo Body (JSON) |
|--------|-----|-------------|-------------------|
| `GET /hobbies/boardgames` | `http://localhost:8080/hobbies/boardgames` | **Lista TODOS** los juegos de mesa | - |
| `GET /hobbies/boardgames/:idBoardgame` | `http://localhost:8080/hobbies/boardgames/5` | **Detalle** del juego de mesa con id 5| - |
| `GET /hobbies/valorationsBoardgame` | `http://localhost:8080/hobbies/valorationsBoardgame` | **Lista TODOS** las valoraciones | - |
| `GET /hobbies/valorationsBoardgame/:idBoardgame` | `http://localhost:8080/hobbies/valorationsBoardgame/1` | **Detalle** las valoraciones del juego con id 1 | - |
| `POST /hobbies/boardgames` | `http://localhost:8080/hobbies/boardgames` | **Crear** un nuevo juego de mesa | `{"name": "Timeline", "numberPlayers": "2-6", "onePlayer": 0, "price": 12.99, "playTime": "15 min", "mecanic": "Cartas de Doble Cara", "age": "8+", "difficulty": "Fácil", "description": "Con su fascinante temática de inventos y descubrimientos, este juego de mesa mantendrá a los jugadores interesados y emocionados a medida que compiten por ser el primero en colocar correctamente todas las cartas en la línea de tiempo.", "yearRelease": 2010, "imageBoardgame": "https://img.pccomponentes.com/articles/1072/10729407/2530-asmodee-timeline-inventos-juego-de-mesa-comprar.jpg", "videoBoardgame": "https://www.youtube.com/watch?v=BKwa3NfB2mo", "imageVideo": "https://i0.wp.com/misutmeeple.com/wp-content/uploads/2017/04/timeline_cartas.jpg?resize=1200%2C661&ssl=1", "imageBoardgame2": "https://juegosdemesayrol.com/wp-content/uploads/4C8A0525.jpg"}` |
| `POST /hobbies/valorationsBoardgame` | `http://localhost:8080/hobbies/valorationsBoardgame` | **Crear** una nueva valoración | `{"idBoardgame": 4,    "namePerson": "Ana", "qualification": 4.2, "review": "Good board game, but could be better."}` |
| `PUT /hobbies/boardgames/:idBoardgame` | `http://localhost:8080/hobbies/boardgames/2` | **Actualizar** juego de mesa con id 2 | `{"name": "Timeline 1ºEdition", "numberPlayers": "2-6", "onePlayer": 0, "price": 12.99, "playTime": "15 min", "mecanic": "Cartas de Doble Cara", "age": "8+",  "difficulty": "Fácil", "description": "Con su fascinante temática de inventos y descubrimientos, este juego de mesa mantendrá a los jugadores interesados y emocionados a medida que compiten por ser el primero en colocar correctamente todas las cartas en la línea de tiempo.", "yearRelease": 2010, "imageBoardgame": "https://img.pccomponentes.com/articles/1072/10729407/2530-asmodee-timeline-inventos-juego-de-mesa-comprar.jpg", "videoBoardgame": "https://www.youtube.com/watch?v=BKwa3NfB2mo", "imageVideo": "https://img.youtube.com/vi/BKwa3NfB2mo/maxresdefault.jpg", "imageBoardgame2": "https://misutmeeple.com/wp-content/uploads/2017/04/timeline_detalle_jugada.jpg"}`|
| `DELETE /hobbies/boardgames/:idBoardgame` | `http://localhost:8080/hobbies/boardgames/11` | **Eliminar** juego de mesa con id 11 y todas sus valoraciones | - |

#### **✅ Respuestas esperadas**

| Método | Código | Título | Mensaje |
|--------|--------|--------|---------|
| `GET /hobbies/boardgames` | 200 | OK | Listado de todos los juegos de mesa registrados en la base de datos. |
| `GET /hobbies/boardgames/:idBoardgame` | 200 | OK | Muestra la información del id del juego de mesa. |
| `GET /hobbies/valorationsBoardgame` | 200 | OK | Listado de todas las valoraciones registradas en la base de datos. |
| `GET /hobbies/valorationsBoardgame/:idBoardgame` | 200 | OK | Muestra las valoraciones del id del juego de mesa. |
| `POST /hobbies/boardgames` | 201| Created | The boardgame has been added correctly. |
| `POST /hobbies/valorationsBoardgame` | 201| Created | The valoration has been added correctly. |
| `PUT /hobbies/boardgames/:idBoardgame` | 204 | No Content | - |
| `PUT /hobbies/boardgames/:idBoardgame` | 204 | No Content | - |

#### **⚠️ Control de errores**

| Código | Método | Explicación | Mensaje | Nota |
|--------|--------|-------------|---------| ---- |
| **404 Not Found** | `POST /hobbies/valorationsBoardgame`  | **No hay calificación o review** | `You must put a qualification and a review.` | - | 
| **404 Not Found** | `POST /hobbies/valorationsBoardgame`  | **La calificacion es menor de 0 o mayor de 10** | `The qualification must be between 0.0 and 10.0.` | - |
| **404 Not Found** | `POST /hobbies/valorationsBoardgame`  | **La review tiene más de 500 caracteres** | `The field review cannot have more than 500 characters.` | - |
| **404 Not Found** | `GET /hobbies/boardgames`  | **Juego de mesa no existe** | `The boardgame has not been founded` | Este mensaje sale cuando buscas por nombre como parámetro | 
| **404 Not Found** | `GET /hobbies/boardgames/:idBoardgame`  | **Juego de mesa no existe** | `The boardgame has not been founded.` | - |
| **404 Not Found** | `GET /hobbies/valorationsBoardgame`  | **Valoración no existe** | `The boardgame has not been founded` | Este mensaje sale cuando buscas por id de juego de mesa como parámetro | 
| **404 Not Found** | `PUT /hobbies/boardgames/:idBoardgame`  | **Juego de mesa no existe** | `The boardgame has not been founded` | - |
| **404 Not Found** | `DELETE /hobbies/boardgames/:idBoardgame`  | **Juego de mesa no existe** | `The boardgame has not been founded` | - |
| **409 Conflict** | `POST /hobbies/boardgames` | **Nombre duplicado** | `The boardgame is already on the list.` | - |
| **409 Conflict** | `POST /hobbies/valorationsBoardgame` | **Falta campo de idBoardgame** | `There is no boardgame to valorate` | - |

#### **💬 Crud movie**

| Método | URL | Descripción | Ejemplo Body (JSON) |
|--------|-----|-------------|-------------------|
| `GET /hobbies/movies` | `http://localhost:8080/hobbies/movies` | **Lista TODAS** las películas | - |
| `GET /hobbies/movies/:id` | `http://localhost:8080/hobbies/movies/5` | **Detalle** de la película con id 5| - |
| `GET /hobbies/valorations` | `http://localhost:8080/hobbies/valorations` | **Lista TODAS** las valoraciones | - |
| `GET /hobbies/valorations/:movie_id` | `http://localhost:8080/hobbies/valorations/1` | **Detalle** las valoraciones de la película con id 1 | - |
| `POST /hobbies/movies` | `http://localhost:8080/hobbies/movies` | **Crear** un nueva nueva película| `{"title":"cenicienta", "description":"Un ladrón que roba secretos", "image":"inception.jpg", "year":2015, "genre":"fanyasia", "director":"waltdisney", "actors":"kjdsfnh", "duration":120}` |
| `POST /hobbies/valorations` | `http://localhost:8080/hobbies/valorations` | **Crear** una nueva valoración | `{"movie_id":2, user_name":"maria", "score": 2.1, "comment":"muy buena"}` |
| `PUT /hobbies/movies/:id` | `http://localhost:8080/hobbies/movies/5` | **Actualizar** película con id 5 | `{"title":"littleprince", "description":"Un ladrón que roba secretos", "image":"inception.jpg", "year":2015, "genre":"fanyasia", "director":"waltdisney", "actors":"kjdsfnh", "duration":120}`|
| `DELETE /hobbies/movies/:id` | `http://localhost:8080/hobbies/boardgames/11` | **Eliminar** pelicula con id 11 y todas sus valoraciones | - |

#### **✅ Respuestas esperadas**

| Método | Código | Título | Mensaje |
|--------|--------|--------|---------|
| `GET /hobbies/movies` | 200 | OK | Listado de todas las películas registradas en la base de datos. |
| `GET /hobbies/movies/:id` | 200 | OK | Muestra la información del id de una película. |
| `GET /hobbies/valorations` | 200 | OK | Listado de todas las valoraciones registradas en la base de datos. |
| `GET /hobbies/valorations/:movie_id` | 200 | OK | Muestra las valoraciones del id de una película. |
| `POST /hobbies/movies` | 201| Created | Película creada correctamente. |
| `POST /hobbies/valorations` | 201| Created | Valoración creada correctamente. |
| `PUT /hobbies/movies/:id` | 204 | No Content | - |
| `DELETE /hobbies/boardgames/:idBoardgame` | 204 | No Content | - |

#### **⚠️ Control de errores**

| Código | Método | Explicación | Mensaje |
|--------|--------|-------------|---------|
| **404 Not Found** | `POST /hobbies/valorations`  | **No hay review** | `El comentario es obligatorio` |
| **404 Not Found** | `GET /hobbies/movies/:id`  | **Película no existe** | `Película no encontrada` |
| **404 Not Found** | `PUT /hobbies/movies/:id`  | **Película no existe** | `Película no encontrada` |
| **404 Not Found** | `DELETE /hobbies/movies/:id`  | **Película no existe** | `Película no encontrada` |
| **409 Conflict** | `POST /hobbies/movies` | **Nombre duplicado** | `Ya existe una película con ese titulo` |
| **409 Conflict** | `POST /hobbies/valorations` | **Falta campo de id** | `La película no existe` |
