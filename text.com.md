# Architecture Design Record: Backend API
## Context:

The backend API is implemented using the [Hono](https://hono.dev/) framework, which is a fast and small web framework for TypeScript and JavaScript.
Components:

## API Routes:
The API routes are defined in app/backend/api/app.ts. Each route is associated with a specific endpoint for handling various functionalities such as authentication, chat, messages, sockets, uploads, and user management.

### GET     /api/auth/
### GET     /api/auth/github/
### GET     /api/
### GET     /api/auth/
### GET     /api/user/
### POST    /api/user/
### DELETE  /api/user/contacts/:
### PUT     /api/user/
### DELETE  /api/user/profile/
### GET     /api/
### GET     /api/user/
### GET     /api/user/username/:
### GET     /api/user/
### POST    /api/chat/
### DELETE  /api/chat/
### POST    /api/chat/
### POST    /api/chat/
### PUT     /api/chat/:
### DELETE  /api/chat/:
### POST    /api/
### GET     /api

## Socket Integration:
Real-time features are implemented using WebSockets. The socketRouter in app/backend/api/socket/index.ts handles WebSocket connections, syncing messages, and chats, and updating message statuses.

## Middleware:
Middleware is used for authentication and other purposes. For instance, the protectedRoute middleware ensures that routes are only accessible to authenticated users.
Middleware integration tests are provided in app/backend/lib/middleware.test.ts.

## Database Integration:
The API interacts with the database using various queries and transactions. For instance, message and chat data are fetched and updated through specific SQL queries.

## Design Considerations:

The backend API is designed to be modular, with each functionality encapsulated in its own router.
WebSockets are leveraged for real-time communication, ensuring that the application can handle live updates efficiently.
Middleware is used to enforce security and other policies, making the API robust and secure.