## Backend Routes

### HTML

+ `GET /` - `FrontPage#Index`

### API EndPoints

**`users`**

+ `POST /api/users` - sign up
+ `GET /api/users` - gets all  users, may not be needed

**`session`**

+ `GET /api/session` - check login
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

**`communities`**

+ `GET /api/communities` - returns community list
+ `GET /api/communities/:id` - returns a community
+ `POST /api/communities` - creates a community
+ `PATCH /api/communities/:id` - edits a community
+ `DELETE /api/communities/:id` - deletes a community

**`channels`**

+ `GET /api/communities/:id/channels` - returns channel list for a community
+ `GET /api/communities/:id/channels/:id` - returns a channel
+ `POST /api/communities/:id/channels` - creates a channel
+ `DELETE /api/communities/:id/channels/:id` - deletes a channel

**`messages`**
+ `GET /api/communities/:communityId/:channelId - returns all messages for a channel
+ `POST /api/communities/:communityId/:channelId` - creates a message in the channel
+ `PATCH /api/communities/:communityId/:channelId/:messageId` - creates a message in the channel
+ `DELETE /api/communities/:communityId/:channelId/:messageId` - creates a message in the channel
