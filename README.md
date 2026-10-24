CST8916 – Remote Data and Real-time Applications

Midterm Project: Designing a Real-time Application with REST, GraphQL, and WebSockets

Group Members
- Azubair Dawd
- Jack Loder
- Tyler Tsang

Project Overview

We selected the real-time chat use case because it clearly demonstrates the need for data requests, updates, and instant two-way communication. It also allows us to compare how REST, GraphQL, and WebSockets support a practical application.

### Section 1 - REST and GraphQL for Data Requests and Updates

For a real time chat application, both REST and GraphQL can be used to retrieve, send, and manage data between the server and the user. With only a REST API, the service can access or modify data using separate endpoints. It can be used by having endpoints that allow the user to use the common REST API commands such as GET to retrieve messages, POST to send messages, and PUT to get the status of messages, such as if the message is delivered or read.

GraphQL allows users to request all the data they need through a single endpoint instead of multiple endpoints as with REST APIs. Users can specify the fields they want in a query or modify data using a mutation. Similar to how it would be done with REST APIs, a query can be used to request messages, timestamps of messages, or even the sender's information. A mutation can be used to create a new message and send it to the server with all the information of the sender and the contents of the message, or have the mutation mark when a message is marked as delivered or read.

For this kind of application, they can also be used together to retrieve and update information for the user based on what the user wants. Examples of where this could be used to get data requests are when a user needs to log into the system, and REST can be used to retrieve the user's account settings, as it would only happen one time when the user first logs in. GraphQL can then be used when the user opens a conversation where a query can be made to retrieve the conversation's messages, sender's information, and the user's information. Then, when a message is attempting to be sent, the GraphQL mutation can be made to send the information to the server to then be delivered to the recipient.

### Section 2 - WebSockets for Real-time Communication

A real time application requires users to send and receive messages without constantly needing to refresh the page. Without real time communication, the application might have to check the server every couple seconds to see if a new message has arrived. WebSockets can solve this by allowing a continuous two way communication between the client and server. Unlike in traditional HTTP requests, which follow a request and response model, WebSocket's establish a persistent connection that allows both sides to exchange messages whenever necessary. 

WebSocket's work by opening a WebSocket connection through and HTTP upgrade handshake. Once the connection is established, the client and server can exchange messages using a full-duplex communication. For example, when a customer sends a message to a support agent in a chat, the message travels through the WebSocket connection to the server. The server processes the message and forwards it to the appropriate agent. The agent can then respond using the same communication method which allows the customer to receive the reply almost immediately.

WebSocket's can also support additional real time features like typing indicators, online/offline statuses, and message delivery notifications. For example, when a support agent starts typing, the application can send a small event through the WebSocket connection to notify the customer. The same approach can be used to update the conversation when a message has been delivered to read. 

One of the main advantages of WebSocket is that they reduce the need for repeated HTTP polling which can lower communication overhead and improve the responsiveness. However, maintaining many simultaneous connection can consume server memory and require additional infrastructure as the application grows. In addition, the system needs to handle disconnected users, reconnections, and message delivery failures. Despite these challenges, WebSockets are well suited for real time chat applications because they allow messages and notifications to be delivered quickly through a persistent two way connection. 

### Section 3: Technology Recommendation and Justification

We recommend using WebSockets as the main communication technology for this chat application. As West (2026) explains, WebSockets establish a persistent, full-duplex connection after an initial HTTP handshake. This allows both users and the server to send messages at any time without creating a new request for every message. WebSockets are therefore more responsive and efficient for chat than polling or long polling, and they can also support features such as typing indicators, online status updates, and read receipts.

Using REST or GraphQL as the primary communication method would be less suitable because both normally rely on separate client requests and server responses. The application would need frequent polling to check for new messages, which can create unnecessary traffic, increase server workload, and introduce delays. GraphQL can request flexible data, but it does not provide a persistent two-way connection unless it is combined with a subscription technology. The benefits of immediate two-way communication make WebSockets the best choice for this chat system.

### Section 4: System Architecture Diagram

```mermaid
flowchart LR
    User1[User 1 Client] <-->|Messages, typing, and status updates| WebSocket[Node.js and Express<br/>WebSocket Server]
    User2[User 2 Client] <-->|Messages, typing, and status updates| WebSocket
    WebSocket <-->|Routes chat events| Chat[Node.js and Express<br/>Chat Service]
    Chat <-->|Stores and retrieves messages| Database[(Chat Database)]
```

### Video 
Youtube link: https://youtu.be/DiMK0lr7uwY

### Contribution Statement: 
- Azubair Dawd: Section 2
- Jack Loder: Section 3,4 and presentation
- Tyler Tsang: Section 1### Video

### References: 
- The Postman Team. (2025, November 25). WebSockets vs HTTP: Key differences explained. Postman Blog. https://blog.postman.com/websockets-vs-http-key-differences-explained/
- West, A. (2026, March 24). *How to build a real-time chat app with WebSockets (and why it works)*. DEV Community. https://dev.to/alanwest/how-to-build-a-real-time-chat-app-with-websockets-and-why-it-works-3m54
- Amazon Web Services. (2026). What’s the difference between GraphQL and REST? https://aws.amazon.com/compare/the-difference-between-graphql-and-rest/
