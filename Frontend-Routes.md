# Frontend Routes

## User Auth

- `/login`  
  Log in form for existing users, including "Demo User" button.

- `/signup`  
  Sign up form for new users.

- `/logout`  
  (Action route, usually triggered by a button in the navigation bar.)


## Users

- `/users/:userId`  
  View user profile (may show videos, playlists, activity, etc.)


## Videos

- `/videos`  
  List all videos, with filter and search options.

- `/videos/new`  
  Form to upload a new video.

- `/videos/:videoId`  
  View video details, play video, show feedback/exit tickets, add to playlist.

- `/videos/:videoId/edit`  
  Edit form for the video (uploader only).


## Exit Tickets (Feedback)

- `/exit-tickets`  
  List all exit tickets submitted by the current user.

- `/videos/:videoId/exit-ticket/new`  
  Submit an exit ticket for a specific video.

- `/exit-tickets/:exitTicketId/edit`  
  Edit an existing exit ticket.


## Playlists

- `/playlists`  
  List all playlists for the current user.

- `/playlists/new`  
  Create a new playlist.

- `/playlists/:playlistId`  
  View a playlist and its videos.

- `/playlists/:playlistId/edit`  
  Edit playlist name, description, videos, or order.


## Filters/Search

- `/videos`  
  (Filters and search are integrated into the videos index/listing page.)


## Misc

- `/`  
  Home/landing page, with general info, featured videos, or call to action.