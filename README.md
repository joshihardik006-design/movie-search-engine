# y
 
A MERN-stack Movie Search Engine — search via OMDb, view full details, save favorites to MongoDB.
 
## Folder structure
```
y/
├── server/   (Node + Express + Mongoose API)
└── client/   (React 18 + React Router)
```
 
## Run it
1. Make sure MongoDB is running.
2. `cd server && npm run dev`
3. In another terminal: `cd client && npm start`
4. Open http://localhost:3000
 
## Environment (already filled in)
server/.env:
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/movie-app
OMDB_API_KEY=56d42f52
CLIENT_URL=http://localhost:3000
```
 
client/.env:
```
REACT_APP_API_URL=http://localhost:5000/api
```
 
## API
| Method | Endpoint                  | Description                     |
| ------ | ------------------------- | ------------------------------- |
| GET    | /api/movies/search?q=...  | Search OMDb by title            |
| GET    | /api/movies/:id           | Movie details by imdbID         |
| GET    | /api/favorites            | List favorites                  |
| POST   | /api/favorites            | Add a favorite                  |
| DELETE | /api/favorites/:id        | Remove a favorite by imdbID     |
