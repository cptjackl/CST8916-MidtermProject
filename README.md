CST8916 – Remote Data and Real-time Applications

Midterm Project: Designing a Real-time Application with REST, GraphQL, and WebSockets

Group Members
- Azubair Dawd
- Jack Loder
- Tyler Tsang

Project Overview

We selected the real-time chat use case because it clearly demonstrates the need for data requests, updates, and instant two-way communication. It also allows us to compare how REST, GraphQL, and WebSockets support a practical application.

### Section 1: REST and GraphQL for Data Requests and Updates




### Section 2: WebSockets for Real-time Communication
A real time application requires users to send and receive messages without constantly needing to refresh the page. Without real time communication, the application might have to check the server every couple seconds to see if a new message has arrived. WebSockets can solve this by allowing a continuous two way communication between the client and server. Unlike in traditional HTTP requests, which follow a request and response model, WebSocket's establish a persistent connection that allows both sides to exchange messages whenever necessary. 

WebSocket's work by opening a WebSocket connection through and HTTP upgrade handshake. Once the connection is established, the client and server can exchange messages using a full-duplex communication. For example, when a customer sends a message to a support agent in a chat, the message travels through the WebSocket connection to the server. The server processes the message and forwards it to the appropriate agent. The agent can then respond using the same communication method which allows the customer to receive the reply almost immediately.

WebSocket's can also support additional real time features like typing indicators, online/offline statuses, and message delivery notifications. For example, when a support agent starts typing, the application can send a small event through the WebSocket connection to notify the customer. The same approach can be used to update the conversation when a message has been delivered to read. 

One of the main advantages of WebSocket is that they reduce the need for repeated HTTP polling which can lower communication overhead and improve the responsiveness. However, maintaining many simultaneous connection can consume server memory and require additional infrastructure as the application grows. In addition, the system needs to handle disconnected users, reconnections, and message delivery failures. Despite these challenges, WebSockets are well suited for real time chat applications because they allow messages and notifications to be delivered quickly through a persistent two way connection. 

### Section 3: Technology Recommendation and Justification

We recommend using WebSockets as the main communication technology for this chat application. As West (2026) explains, WebSockets establish a persistent, full-duplex connection after an initial HTTP handshake. This allows both users and the server to send messages at any time without creating a new request for every message. WebSockets are therefore more responsive and efficient for chat than polling or long polling, and they can also support features such as typing indicators, online status updates, and read receipts.

Using REST or GraphQL as the primary communication method would be less suitable because both normally rely on separate client requests and server responses. The application would need frequent polling to check for new messages, which can create unnecessary traffic, increase server workload, and introduce delays. GraphQL can request flexible data, but it does not provide a persistent two-way connection unless it is combined with a subscription technology. WebSockets do require careful production planning, including authentication, message persistence, automatic reconnection, rate limiting, and a pub/sub layer when multiple server instances are used. These requirements are manageable, and the benefits of immediate two-way communication make WebSockets the best choice for this chat system.

### Section 4: System Architecture Diagram

```mermaid
flowchart LR
    User1[User 1 Client] <--> WebSocket[WebSocket Server]
    User2[User 2 Client] <--> WebSocket
    WebSocket --> Chat[Chat Service]
    Chat --> Database[(Chat Database)]
```


References: 
- The Postman Team. (2025, November 25). WebSockets vs HTTP: Key differences explained. Postman Blog. https://blog.postman.com/websockets-vs-http-key-differences-explained/
- West, A. (2026, March 24). *How to build a real-time chat app with WebSockets (and why it works)*. DEV Community. https://dev.to/alanwest/how-to-build-a-real-time-chat-app-with-websockets-and-why-it-works-3m54
