# Wireframes

## Home Page (`/`)

```
+--------------------------------------------+
|  [Logo]      [Login] [Sign Up] [Demo User] |
+--------------------------------------------+
|                                            |
|           Welcome to [App Name]!           |
|                                            |
|   [Search Bar]                             |
|   [Filter Options: Category, Date, etc.]   |
|                                            |
|   Featured Videos:                         |
|   +-------------------------------+        |
|   | [Video Thumbnail] [Title]     |        |
|   +-------------------------------+        |
|   | [Video Thumbnail] [Title]     |        |
|   +-------------------------------+        |
|                                            |
+--------------------------------------------+
```

---

## Login/Signup Page (`/login`, `/signup`)

```
+----------------------+
|        Login         |
+----------------------+
| Email or Username [] |
| Password         []  |
| [Log In Button]      |
| [Demo User]          |
| [Sign Up Link]       |
+----------------------+

+----------------------+
|        Sign Up       |
+----------------------+
| Email           []   |
| Username        []   |
| Password        []   |
| [Sign Up Button]     |
| [Login Link]         |
+----------------------+
```

---

## Videos List Page (`/videos`)

```
+-------------------------------------------------+
|   [Logo] [Home] [Videos] [Playlists] [User]     |
+-------------------------------------------------+
|   [Search Bar] [Filter Dropdowns] [Add Video]   |
|                                                 |
|   +-----------------------------------------+   |
|   | [Thumbnail] [Title] [Uploader] [More]  |   |
|   +-----------------------------------------+   |
|   | [Thumbnail] [Title] [Uploader] [More]  |   |
|   +-----------------------------------------+   |
|                                                 |
+-------------------------------------------------+
```

---

## Video Detail Page (`/videos/:videoId`)

```
+-------------------------------------------------+
|   [Logo] [Home] [Videos] [Playlists] [User]     |
+-------------------------------------------------+
|   [Video Player]                                |
|   Title: [Video Title]                          |
|   By: [Uploader Username]                       |
|   Description: [Video Description]              |
|   [Add to Playlist] [Edit] [Delete]             |
|                                                 |
|   --- Exit Tickets (Feedback) ---               |
|   [Add Exit Ticket]                             |
|   +-------------------------------+             |
|   | User: Ccichariy | [Edit]      |             |
|   | "Great explanation!"          |             |
|   +-------------------------------+             |
|   | User: DemoUser   | [Edit]     |             |
|   | "Helpful video."              |             |
|   +-------------------------------+             |
+-------------------------------------------------+
```

---

## Playlists Page (`/playlists`)

```
+----------------------------------------------+
| [Logo] [Home] [Videos] [Playlists] [User]    |
+----------------------------------------------+
| [Create Playlist]                            |
|                                              |
| +------------------------------+             |
| | Playlist: Algebra 1          | [Edit]      |
| | Videos: [x]                  | [Delete]    |
| +------------------------------+             |
| | Playlist: Geometry           | [Edit]      |
| | Videos: [y]                  | [Delete]    |
| +------------------------------+             |
+----------------------------------------------+
```

---

## Playlist Detail Page (`/playlists/:playlistId`)

```
+-------------------------------------------------+
| [Logo] [Home] [Videos] [Playlists] [User]       |
+-------------------------------------------------+
| Playlist: Algebra 1 [Edit] [Delete]             |
| Description:                                   |
| [Description text]                             |
|                                                |
| --- Videos in Playlist ---                      |
| +-------------------------------+               |
| | [Thumbnail] [Title] [Remove]  |               |
| +-------------------------------+               |
| | [Thumbnail] [Title] [Remove]  |               |
| +-------------------------------+               |
+-------------------------------------------------+
```

---

## Exit Tickets List (`/exit-tickets` or `/videos/:videoId/exit-ticket/new`)

```
+-----------------------------------------+
| [Logo] [Home] [Videos] [Playlists]      |
+-----------------------------------------+
| [Submit Exit Ticket for Video: Title]   |
| [Text Area]                             |
| [Submit Button]                         |
|                                         |
| --- My Previous Exit Tickets ---         |
| +---------------------------+           |
| | "I learned a lot!" [Edit] |           |
| +---------------------------+           |
+-----------------------------------------+
```