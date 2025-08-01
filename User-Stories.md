# User Stories

## Users

**Sign Up**  
If I am a visitor who is not registered, I can create an account by signing up on the website using a sign-up form. The form requires my email, username, and password. If my information is valid, I am automatically logged in and gain access to features for registered users. If there are validation errors, the website notifies me which fields need correction and retains my username and email so I can easily fix mistakes, without having to start over.  
**Route:** `/signup`

**Log In**  
If I am a registered user, I can log in using my email or username and password. If my credentials are correct, I am logged in and can access features specific to my account. If my credentials are incorrect, the website will notify me and retain my email or username in the form for easy correction.  
**Route:** `/login`

**Demo User Access**  
If I am not registered, I can use a "Demo User" button on the login or signup form to access the website as a demo user. By clicking this button, I am logged in without creating an account and can explore user features.  
**Routes:** `/login`, `/signup`

**Log Out**  
If I am a registered user, I can log out by clicking a visible "Log Out" button in the navigation. This ends my session and redirects me to the Home page, keeping my account secure.  
**Routes:** `/businesses`, `/login`

## Videos

**View Videos**  
As a user, I can browse a list of all videos available on the platform. When logged in, I can view details for each video, including title, description, and uploader information.  
**Route:** `/videos`

**Upload Video**  
When logged in, I can upload new videos using a form. I provide the title, description, and video file or link. The video is added to the platform and displayed to other users.  
**Route:** `/videos/new`

**Edit or Delete Video**  
If I am the uploader, I can edit or delete my videos. Editing allows me to update the title or description; deleting removes the video from the platform.  
**Routes:** `/videos/:videoId/edit`, `/videos/:videoId`

## Exit Tickets

**Submit Exit Ticket**  
For each video, I can submit an exit ticket—my feedback, reflection, or answer—using a form. The exit ticket is linked to my account and the video.  
**Route:** `/videos/:videoId/exit-ticket/new`

**View Exit Tickets**  
Users can see exit tickets submitted for a video, offering insights or reflections from others.  
**Route:** `/videos/:videoId`

**Edit or Delete Exit Ticket**  
I can edit or delete my own exit tickets if I need to change my response or remove it.  
**Route:** `/exit-tickets/:exitTicketId/edit`

## Filters

**Search and Filter Videos**  
I can search for videos by title, uploader, or tags. I can also filter videos by category, date, or other criteria to narrow results and find content that matches my interests.  
**Route:** `/videos`

**Save Filters**  
I can save my favorite filter settings to quickly access relevant videos in future sessions.

## Playlists

**Create Playlist**  
As a logged-in user, I can create playlists by giving them a name and description, and add videos to organize content as I like.  
**Route:** `/playlists/new`

**Add/Remove Videos from Playlist**  
I can add videos to my playlists or remove them, controlling the playlist content and order.  
**Route:** `/playlists/:playlistId`

**View or Edit Playlist**  
I can view any playlist, and if I own it, edit its name, description, or video order.  
**Route:** `/playlists/:playlistId/edit`