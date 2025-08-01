# User Auth

Get User

Log in User
# API Routes

## User Auth

| Method | Route             | Description                      |
|--------|-------------------|----------------------------------|
| GET    | `/api/users/:id`  | Get current user info by ID      |
| POST   | `/api/auth/login` | Log in user                      |
| POST   | `/api/auth/signup`| Sign up new user                 |

---

## Videos

| Method | Route                      | Description                                      |
|--------|----------------------------|--------------------------------------------------|
| GET    | `/api/videos`              | Get all videos                                   |
| GET    | `/api/videos/user/:userId` | Get all videos owned by current user             |
| GET    | `/api/videos/:id`          | Get details of a video by ID                     |
| POST   | `/api/videos`              | Create new video post (or math instructions)     |
| PUT    | `/api/videos/:id`          | Edit a video by ID                               |
| DELETE | `/api/videos/:id`          | Delete a video by ID                             |

---

## Exit Tickets

| Method | Route                                | Description                                     |
|--------|--------------------------------------|-------------------------------------------------|
| GET    | `/api/exit-tickets/user/:userId`     | Get all exit tickets of the current user        |
| GET    | `/api/exit-tickets/video/:videoId`   | Get all exit tickets by a video's ID            |
| POST   | `/api/exit-tickets/video/:videoId`   | Create an exit ticket for a video by video ID   |
| POST   | `/api/exit-tickets/:id`              | Add an exit ticket by exit ticket's ID          |
| PUT    | `/api/exit-tickets/:id`              | Edit an exit ticket by ID                       |
| DELETE | `/api/exit-tickets/:id`              | Delete an exit ticket by ID                     |