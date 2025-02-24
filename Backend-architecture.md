# Architecture Design Record: Backend API
## Context:

The backend API is implemented using the [Hono](https://hono.dev/) framework, which is a fast and small web framework for TypeScript and JavaScript.
Components:

## API Routes:
The API routes are defined in app/backend/api/app.ts. Each route is associated with a specific endpoint for handling various functionalities such as authentication, chat, messages, sockets, uploads, and user management.

### GET     /api/auth/github/
initiates the OAuth 2.0 flow with github
### GET     /api/auth/github/callback
handles the user insertion and session creation once the user has given our app access to their user data
### GET     /api/auth/
Authenticates the current user and retrieves their user data
### GET     /api/auth/signout/
signs out the user by invalidating their session
### GET     /api/user/contacts
retrieves a users contacts
### POST    /api/user/contacts
creates a new contact
### DELETE  /api/user/contacts/:id
deletes a specific contact by the contacts id
### PUT     /api/user/profile
updates the user profile, mainly displayName
### DELETE  /api/user/profile/avatar
deletes a users avatar
### GET     /api/user
retrieves the current user data if authenticated. Can be used to check authentications state without throwing errors
### GET     /api/user/chats
retrieves a users chats
### GET     /api/user/username/:username
retrieves a specific user by their unique username
### GET     /api/user/search
searches a user by username or email
### POST    /api/chat/membership
adds a membership to a group chat
### DELETE  /api/chat/membership
removes a member from a group chat
### POST    /api/chat/direct
creates a new direct chat
### POST    /api/chat/group
creates a new group chat
### PUT     /api/chat/:id
updates a chats name
### DELETE  /api/chat/:id
deletes a chat
### POST    /api/message
Posts a new chat and publishes it to active users
### GET     /api
confirms a connection can be established.

## Socket Integration:
Real-time features are implemented using WebSockets. The socketRouter in app/backend/api/socket/index.ts handles WebSocket connections, syncing messages, and chats, and updating message statuses. It is centered around a publish subscribe system, where each user has their own channel they get sent events on.

## Middleware:
Middleware is used for authentication and other purposes. For instance, the protectedRoute middleware ensures that routes are only accessible to authenticated users.
Middleware integration tests are provided in app/backend/lib/middleware.test.ts.

## Database Integration:
The API interacts with the database using various queries and transactions. For instance, message and chat data are fetched and updated through specific SQL queries. The ORM for database migrations and query building is Drizzle. It also infers types and validation schemas for API routes.