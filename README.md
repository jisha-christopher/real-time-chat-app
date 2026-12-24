# real-time-chat-app
# Real-Time Chat Application

## Project Description

This project is a basic real-time chat application developed using Node.js, Express.js and Socket.IO.

It allows users to join a chat room, exchange messages instantly and view currently active users.

## Technologies Used

- Node.js
- Express.js
- Socket.IO
- HTML
- CSS
- JavaScript

## Installation

1. Install Node.js.
2. Open the project folder in VS Code.
3. Open the terminal.
4. Run the following command:

npm install

## Running the Application

Run the following command:

npm run dev

Open the browser and visit:

http://localhost:3000

## Features

- User joining
- Real-time messaging
- Active user list
- Join and leave notifications
- Connection error handling
- Server-side event logging

## How Real-Time Messaging Works

Socket.IO establishes a connection between the client and server.

When a user sends a message, the client emits an event to the server. The server broadcasts that message to all connected clients using Socket.IO.

This allows messages to appear instantly without refreshing the browser.
## By
Jisha.C
