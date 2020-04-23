### HTML
* `GET /StaticPagesController#root`
### API Endpoints
`users`
* `GET /api/users`
  * returns all users and their associated information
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
* `GET /api/servers`
  * returns all servers owned by user (filtered by `data`, `params`)
* `GET /api/servers/:id`
  * returns a server
* `POST /api/servers`
  * create a new server
* `PATCH /api/servers/:id`
  * update a server's details
* `DELETE /api/servers/:id`
  * delete a server
___
`channels`
* `GET /api/servers/server_id/channels`
  * returns all channels connected to server
* `GET /api/servers/server_id/channels/:id`
  * returns a channel
* `POST /api/servers/server_id/channels`
  * create a new channel
* `PATCH /api/servers/server_id/channels/:id`
  * update a channel's details
* `DELETE /api/servers/server_id/channels/:id`
  * delete a channel
___
`messages`
* `GET /api/servers/server_id/channels/channel_id/messages`
  * returns all messages connected to channel
* `POST /api/servers/server_id/channels/channel_id/messages/`
  * new message
* `PATCH /api/servers/server_id/channels/channel_id/messages/:id`
  * edit a message
* `DELETE /api/servers/server_id/channels/channel_id/messages/:id`
  * delete a message