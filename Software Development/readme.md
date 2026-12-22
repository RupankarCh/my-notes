# SDLC: Software Development Life Cycle
<img width="627" height="627" alt="image" src="https://github.com/user-attachments/assets/31dc8e0a-6ef6-4e88-be84-28325ba5c66d" />

# Dependency: 
**an external component, such as a library, framework, or package, that an application requires to function properly**. It enables developers to reuse pre-written, tested code rather than building everything from scratch, which enhances efficiency but requires management to prevent security risks.

# Architecture
## Monolithic Architecture: 
A monolithic architecture is a traditional **software development model where all functional components of an application**, such as the user interface, business logic, and data access are **tightly coupled, built, and deployed together as a single, unified codebase.** 

## Microservice Architecture: 
A microservice architecture is a **software development model's design approach that structures an application as a collection of small, loosely coupled, and independently deployable services** organized around specific business capabilities. 

## Communication between microservices:
- **Synchronous Connection**: From one service, Request goes to API endpoint.
- **Asynchronous Connection**: **Middleware Between Microservices** (Message Broker) (**e.g., RabitMQ,Apache Kafka**) It uses it's brain and serves the request to dedicated service.

## Usage: 
Microservice architecture-**Large Application**, Monolithic Architecture-**Small projects**


Technologies like WebSockets allow bidirectional communication between client and server,  enabling instant updates. 
APIs: 

JWT tokens (stateless auth)
OAuth access tokens
Single-page apps with API auth

<img width="689" height="368" alt="image" src="https://github.com/user-attachments/assets/52196440-e7a2-4720-9557-b31b717ea1b0" />

Value Types:
String
Number
Boolean
Null
Object
Array (Collection of objects)
Each value pair ended with } creates a separate object.

Terms
```
- HTML(HyperText Markup Language): defines the structure of web pages, wrapping content in tags like <h1>, <p>, and <img> 
- CSS (Cascading Style Sheets): defines the style of HTML elements: colors, fonts, sizes, alignment, and backgrounds. . CSS syntax is different from HTML: instead of tags, you write rules.
- JavaScript is at the core of modern websites. Without it, sites are static: no animations, no pop-ups, no sounds and notifications, no interactivity.
```

Browser Website Opening Workflow:
1. Type and Enter the website
2. DNS resolution and Connection
<img width="1800" height="2007" alt="678ecc92c80aa206339f0f23-1795443461218" src="https://github.com/user-attachments/assets/a1e95f04-b7d1-47ca-88f0-290186140648" />


HTTP Requests:
GET: Used when you simply open the page in a web browser
- User-Agent header describes your browser and OS
POST: Used when you log in, send a form, add a comment, etc.
DELETE: Used when you want to delete a comment, user, etc.

