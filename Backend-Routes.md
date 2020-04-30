### HTML
* `GET /StaticPagesController#root`
### API Endpoints
`users`
* `GET /api/users/:id`
  * returns a user profile and their associated information
* `POST /api/users`
  * sign up
___
`session`
* `POST /api/session`
  * log in
* `DELETE /api/session`
  * log out
___
`servers`
* `GET /api/users/:user_id/servers`
  * returns all servers owned by user (filtered by `data`, `params`)
* `GET /api/users/:user_id/servers/:id`
  * returns a server
* `POST /api/users/:user_id/servers`
  * create a new server when logged in
* `PATCH /api/servers/:id`
  * update a server's details
* `DELETE /api/users/:user_id/servers/:id`
  * delete a server
___
`channels`
* `GET /api/servers/:server_id/channels`
  * returns all channels connected to server
* `GET /api/servers/:server_id/channels/:id`
  * returns a channel
* `POST /api/servers/:server_id/channels`
  * create a new channel
* `PATCH /api/servers/:server_id/channels/:id`
  * update a channel's details
* `DELETE /api/servers/:server_id/channels/:id`
  * delete a channel
___
`messages`
* `GET /api/channels/:channel_id/messages`
  * returns all messages connected to channel
* `POST /api/channels/:channel_id/messages/`
  * new message
* `PATCH /api/channels/:channel_id/messages/:id`
  * edit a message
* `DELETE /api/channels/:channel_id/messages/:id`
  * delete a message