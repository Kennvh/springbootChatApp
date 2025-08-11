# Spring Boot WebSocket Chat Application

A real-time chat application built with Spring Boot, WebSocket, and STOMP protocol. This application allows multiple users to join a chat room and exchange messages in real-time.

## 🚀 Features

- **Real-time Messaging**: Instant message delivery using WebSocket technology
- **User Join/Leave Notifications**: Automatic notifications when users join or leave the chat
- **Responsive Design**: Modern, mobile-friendly UI with clean styling
- **User Avatars**: Color-coded avatars for each user
- **Message History**: View all messages in the current session
- **Username-based Chat**: Simple username entry to join the chat room

## 🛠️ Technology Stack

### Backend
- **Spring Boot 3.5.4**: Main framework
- **Spring WebSocket**: WebSocket support
- **STOMP Protocol**: Message routing and handling
- **Lombok**: Reduces boilerplate code
- **Java 17**: Programming language

### Frontend
- **HTML5**: Structure
- **CSS3**: Styling and responsive design
- **JavaScript (ES5)**: Client-side functionality
- **SockJS**: WebSocket client library
- **STOMP.js**: STOMP client library

## 📁 Project Structure

```
chatProject/
├── src/
│   ├── main/
│   │   ├── java/com/kennvh/chat/
│   │   │   ├── ChatApplication.java          # Main application class
│   │   │   ├── ChatController.java           # WebSocket message handlers
│   │   │   ├── ChatMessage.java              # Message entity
│   │   │   ├── MessageType.java              # Message type enum
│   │   │   └── config/
│   │   │       ├── WebSocketConfig.java      # WebSocket configuration
│   │   │       └── WebSocketEventListener.java # Disconnect event handler
│   │   └── resources/
│   │       ├── application.properties        # Application configuration
│   │       └── static/
│   │           ├── index.html                # Main HTML page
│   │           ├── css/main.css              # Stylesheets
│   │           └── js/main.js                # Client-side JavaScript
│   └── test/
│       └── java/com/kennvh/chat/
│           └── ChatApplicationTests.java     # Basic tests
├── pom.xml                                   # Maven dependencies
└── README.md                                 # This file
```

## 🚀 Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- Modern web browser

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/spring-boot-chat.git
   cd spring-boot-chat
   ```

2. **Build the project**
   ```bash
   ./mvnw clean install
   ```

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

4. **Access the application**
   - Open your web browser
   - Navigate to `http://localhost:8080`
   - Enter a username to join the chat

### Alternative: Using Maven Wrapper (Windows)

```bash
mvnw.cmd spring-boot:run
```

## 🎯 How It Works

### Architecture Overview

1. **WebSocket Connection**: Clients connect to `/ws` endpoint using SockJS
2. **STOMP Protocol**: Messages are routed using STOMP over WebSocket
3. **Message Flow**:
   - User joins → `JOIN` message sent to `/topic/public`
   - User sends message → `CHAT` message sent to `/topic/public`
   - User leaves → `LEAVE` message sent to `/topic/public`

### Key Components

#### Backend Components

- **ChatController**: Handles incoming WebSocket messages
  - `/app/chat.sendMessage`: Processes chat messages
  - `/app/chat.addUser`: Handles user join requests

- **WebSocketConfig**: Configures WebSocket endpoints and message broker
  - `/ws`: WebSocket endpoint
  - `/app`: Application destination prefix
  - `/topic`: Topic destination prefix

- **WebSocketEventListener**: Handles user disconnection events

#### Frontend Components

- **Username Page**: Initial page for entering username
- **Chat Page**: Main chat interface with message area
- **Real-time Updates**: Automatic message display and user notifications

## 🔧 Configuration

### Application Properties

The application uses minimal configuration:

```properties
spring.application.name=chat
```

### WebSocket Configuration

- **Endpoint**: `/ws` (with SockJS fallback)
- **Application Prefix**: `/app`
- **Topic Prefix**: `/topic`
- **Public Topic**: `/topic/public`

## 🎨 UI Features

### Design Highlights

- **Clean Interface**: Modern, minimalist design
- **Responsive Layout**: Works on desktop and mobile devices
- **Color-coded Avatars**: Each user gets a unique colored avatar
- **Real-time Status**: Shows connection status and user join/leave events
- **Smooth Transitions**: Seamless transition from username entry to chat

### CSS Features

- Flexbox and Grid layouts
- Mobile-first responsive design
- Smooth animations and transitions
- Modern color scheme and typography

## 🧪 Testing

Run the test suite:

```bash
./mvnw test
```

The project includes basic Spring Boot context loading tests.

## 🐛 Troubleshooting

### Common Issues

1. **Port Already in Use**
   ```bash
   # Kill process on port 8080
   lsof -ti:8080 | xargs kill -9
   ```

2. **Java Version Issues**
   - Ensure Java 17+ is installed
   - Check with: `java -version`

3. **Maven Issues**
   - Clear Maven cache: `./mvnw clean`
   - Update dependencies: `./mvnw dependency:resolve`

### Browser Compatibility

- Chrome 16+
- Firefox 11+
- Safari 6+
- Edge 12+

## 📝 API Endpoints

### WebSocket Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/ws` | WebSocket | WebSocket connection endpoint |
| `/app/chat.sendMessage` | STOMP | Send chat message |
| `/app/chat.addUser` | STOMP | Add user to chat |
| `/topic/public` | STOMP | Subscribe to public messages |

### Message Types

- `JOIN`: User joined the chat
- `CHAT`: Regular chat message
- `LEAVE`: User left the chat
