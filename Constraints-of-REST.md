**REST** (**RE**presentational **S**tate **T**ransfer) is an architectural style for building distributed hypermedia systems. It is defined by a set of constraints that, when applied to a system, enable desirable properties such as performance, scalability, simplicity, and modifiability.

#### 1. Uniform Interface
This constraint simplifies and decouples the architecture, which enables each part to evolve independently. It includes:
- **Identification of Resources**: Resources are identified in requests using URIs.
- **Manipulation of Resources Through Representations**: Clients interact with resources by exchanging representations of these resources.
- **Self-Descriptive Messages**: Each message includes enough information to describe how to process the message.
- **Hypermedia as the Engine of Application State (HATEOAS)**: Clients interact with the application entirely through hypermedia provided dynamically by application servers.

#### 2. Stateless
Each request from a client to a server must contain all the information needed to understand and process the request. The server does not store any state about the client session on the server side.

#### 3. Cacheable
Responses must define themselves as cacheable or not. If a response is cacheable, then a client cache is given the right to reuse that response data for later, equivalent requests.

#### 4. Client-Server
The client-server constraint enforces the separation of concerns. By separating the user interface concerns from the data storage concerns, we improve the portability of the user interface across multiple platforms and improve scalability by simplifying the server components.

#### 5. Layered System
A client cannot ordinarily tell whether it is connected directly to the end server or to an intermediary along the way. Intermediary servers can improve system scalability by enabling load-balancing and shared caches.

#### 6. Code on Demand (Optional)
Servers can temporarily extend or customize the functionality of a client by transferring executable code. Examples include compiled components such as Java applets and client-side scripts such as JavaScript.