# Board Game Catalog
![home page](homepage.png)
![game detail page](detail.png)

## 1. Student and project

- **Student ID:** A26352
- **Student name:** Tereza Musilová
- **Project title:** Board Game Catalog
- **Short description:** Web application for browsing and searching board games, viewing their details, and adding, editing or deleting entries. Each game is associated with a genre.

## 2. Technology stack

- **Backend:** Java 21, Spring Boot 4.1.2, Spring Data MongoDB, Gradle
- **Client:** React 19, Vite 8, React Router, Reactstrap and Bootstrap
- **Database:** MongoDB Atlas
- **API testing tool:** Thunder Client

## 3. Data model

The application uses MongoDB collections `games` and `genres`.

### Collection A: `games`

| Field | Type | Description |
|---|---|---|
| `_id` | String / ObjectId | MongoDB document ID |
| `id` | Integer | Custom game ID |
| `name` | String | Game title |
| `price` | Integer | Price |
| `publisher` | String | Publisher |
| `year` | Integer | Publication year |
| `description` | String | Game description |
| `genreId` | Integer | ID of the related genre |

### Collection B: `genres`

| Field | Type | Description |
|---|---|---|
| `_id` | String / ObjectId | MongoDB document ID |
| `id` | Integer | Custom genre ID |
| `name` | String | Genre name |
| `description` | String | Genre description |

### Relationship

The common relationship field is `games.genreId` and `genres.id`. A game belongs to one genre. The API and client use `genreId` to find the matching genre by `id`.

## 4. Text index

- **Collection:** `games`
- **Indexed fields:** `name` and `description`
- **MongoDB index definition:**

```javascript
db.games.createIndex({ name: "text", description: "text" })
```

- **MongoDB text search query:** A MongoDB text search is represented as:

```javascript
{ $text: { $search: "<search phrase>" } }
```

- **API usage:** `GET /api/games/search?query=<text>` searches the indexed `name` and `description` fields using MongoDB text search. The `query` parameter is required; a missing or blank value returns `400 Bad Request`.

## 5. API endpoints

| Method | URL | Description |
|---|---|---|
| `GET` | `/api/games` | Get all games, sorted by name |
| `GET` | `/api/games/count` | Get the number of games |
| `GET` | `/api/games/{id}` | Get one game by its custom `id` |
| `GET` | `/api/games/search?query={text}` | Search games by text in title and description |
| `GET` | `/api/games/cheap?maxPrice={price}` | Get games priced below `maxPrice` (exclusive); missing values or values below 1 return `400` |
| `GET` | `/api/genres/{id}/games` | Get games belonging to a genre |
| `POST` | `/api/games` | Create a new game |
| `PUT` | `/api/games/{id}` | Update an existing game |
| `DELETE` | `/api/games/{id}` | Delete a game |
| `GET` | `/api/genres` | Get all genres, sorted by name |
| `GET` | `/api/genres/count` | Get the number of genres |
| `GET` | `/api/genres/{id}` | Get one genre by its custom `id` |

## 6. How to run

### 1. Import the data

Create a database named `boardgames` in MongoDB Atlas and import both JSON files. The JSON files can be imported in MongoDB Compass or with `mongoimport`:

```powershell
mongoimport --uri="<MongoDB connection URI>" --db=boardgames --collection=games --file=database/games.json --jsonArray
mongoimport --uri="<MongoDB connection URI>" --db=boardgames --collection=genres --file=database/genres.json --jsonArray
```

Create the text index in MongoDB Compass or in `mongosh`:

```javascript
use boardgames
db.games.createIndex({ name: "text", description: "text" })
```

### 2. Configure the backend

The backend reads its MongoDB connection settings directly from `backend/src/main/resources/application.properties`. Set `spring.mongodb.uri` to your MongoDB connection URI and `spring.mongodb.database` to `boardgames`. The application listens on port `8080`.

No `.env` file or `MONGODB_URI` environment variable is required. Do not commit real database credentials to source control. If the password contains reserved URI characters, URL-encode them in the connection URI. For MongoDB Atlas, also make sure the database user has access and the client IP is allowed in the cluster's network access settings.

### 3. Install dependencies

Run each command below from the repository root. The backend dependencies are managed by Gradle:

```powershell
cd backend
.\gradlew.bat test
```

Install the client dependencies from the repository root:

```powershell
cd client
npm install
```

### 4. Start the backend

From the repository root:

```powershell
cd backend
.\gradlew.bat bootRun
```

The API runs at `http://localhost:8080`.

### 5. Start and open the client

In a second terminal, from the repository root:

```powershell
cd client
npm run dev
```

Open the URL displayed by Vite, normally `http://localhost:5173`. Vite proxies `/api` requests to `http://localhost:8080`.
