# Slice Routes

## Frontend Routes
* `/login`
* `/signup`
* `/homepage` - photo feed, homepage
* `/users/:userId` - photos and albums for user
* `/photos/new` - upload new photo
* `/photo/:photoId` - photo show
* `/photo/:photoId/edit` - update a photo
* `/albums/:albumId` - album show
* `/albums/new` - create new album
* `/tags/:tagId` - tag show
* `/tags/new` - create a tag

## API Endpoints

### users
* POST `/api/users` - sign up

### session
* POST `/api/session` - log in
* DELETE `/api/session` - log out

### photo
* GET `/api/photo` - returns relevant photo (filtered by data/params)
* GET `/api/photo/:id` - returns photo
* POST `/api/photo` - create a photo
* PATCH `/api/photo/:id` - edit a photo
* DELETE `/api/photo/:id` - delete a photo

### albums
* GET `/api/users/:userId/albums` - shows user's albums
* GET `/api/albums/:id` - shows specific album
* POST `/api/albums` - create album
* PATCH `/api/albums/:id` - edit an album
* DELETE `/api/albums/:id` - delete album

### tags
* GET `/api/tags/:id` - shows all photos under a tag
* POST `/api/tag` - create a tag

### comments
* POST `/api/photos/:photoId/comments` - comment on a photo
* PATCH `/api/comments/:id` - update a comment
* DELETE `/api/comments/:id` - delete a comment
