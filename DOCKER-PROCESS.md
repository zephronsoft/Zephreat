# Docker Environment Setup and Information Flow

This document outlines the Docker configuration and containerization process for the Enatega food delivery system, along with the information flow between different services.

## Container Architecture

```mermaid
graph TB
    subgraph Frontend Services
        A[Admin Dashboard<br/>Port: 3000]
        W[Web App<br/>Port: 3001]
        M[Mobile App<br/>Dev Port: 8081]
        R[Restaurant App<br/>Dev Port: 8082]
        D[Rider App<br/>Dev Port: 8083]
    end
    
    subgraph Backend Services
        API[GraphQL API<br/>Port: 4000]
        DB[(MongoDB<br/>Port: 27017)]
        REDIS[Redis Cache<br/>Port: 6379]
    end
    
    subgraph External Services
        FB[Firebase]
        S3[File Storage]
        PAY[Payment Gateway]
    end
    
    A --> API
    W --> API
    M --> API
    R --> API
    D --> API
    
    API --> DB
    API --> REDIS
    API --> FB
    API --> S3
    API --> PAY
```

## Docker Compose Configuration

Create a `docker-compose.yml` file in the root directory:

```yaml
version: '3.8'

services:
  # Admin Dashboard
  admin:
    build:
      context: ./enatega-multivendor-admin
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    volumes:
      - ./enatega-multivendor-admin:/app
      - /app/node_modules

  # Web App
  web:
    build:
      context: ./enatega-multivendor-web
      dockerfile: Dockerfile
    ports:
      - "3001:3000"
    environment:
      - NODE_ENV=development
    volumes:
      - ./enatega-multivendor-web:/app
      - /app/node_modules

  # Mobile App Development Environment
  mobile_dev:
    build:
      context: ./enatega-multivendor-app
      dockerfile: Dockerfile.dev
    ports:
      - "8081:8081"
    environment:
      - NODE_ENV=development
    volumes:
      - ./enatega-multivendor-app:/app
      - /app/node_modules

  # Restaurant App Development Environment
  restaurant_dev:
    build:
      context: ./enatega-multivendor-restaurant
      dockerfile: Dockerfile.dev
    ports:
      - "8082:8081"
    environment:
      - NODE_ENV=development
    volumes:
      - ./enatega-multivendor-restaurant:/app
      - /app/node_modules

  # Rider App Development Environment
  rider_dev:
    build:
      context: ./enatega-multivendor-rider
      dockerfile: Dockerfile.dev
    ports:
      - "8083:8081"
    environment:
      - NODE_ENV=development
    volumes:
      - ./enatega-multivendor-rider:/app
      - /app/node_modules

  # MongoDB
  mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

  # Redis
  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mongodb_data:
  redis_data:
```

## Dockerfile Configurations

### 1. Admin Dashboard (enatega-multivendor-admin/Dockerfile)
```dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### 2. Web App (enatega-multivendor-web/Dockerfile)
```dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### 3. Mobile Apps Development (Dockerfile.dev)
```dockerfile
FROM node:16-alpine

WORKDIR /app

# Install React Native CLI and dependencies
RUN apk add --no-cache bash git openssh
RUN npm install -g react-native-cli

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 8081

CMD ["npm", "start"]
```

## Information Flow

### 1. Authentication Flow
```mermaid
sequenceDiagram
    participant User
    participant App
    participant API
    participant Firebase
    participant DB

    User->>App: Login Request
    App->>API: Authentication Request
    API->>Firebase: Verify Credentials
    Firebase-->>API: Auth Token
    API->>DB: Get User Data
    DB-->>API: User Info
    API-->>App: Auth Response + User Data
    App-->>User: Login Success
```

### 2. Order Flow
```mermaid
sequenceDiagram
    participant Customer
    participant CustomerApp
    participant API
    participant Restaurant
    participant Rider
    
    Customer->>CustomerApp: Place Order
    CustomerApp->>API: Create Order
    API->>Restaurant: New Order Notification
    Restaurant->>API: Accept Order
    API->>Rider: Order Assignment
    Rider->>API: Accept Delivery
    API->>CustomerApp: Order Status Updates
    Rider->>API: Order Delivered
    API->>CustomerApp: Delivery Complete
```

## Setup Instructions

1. **Prerequisites:**
   - Docker Engine
   - Docker Compose
   - Git

2. **Clone the Repository:**
   ```bash
   git clone <repository-url>
   cd react-native-based-food-delivery-app
   ```

3. **Environment Configuration:**
   - Create `.env` files for each service
   - Configure Firebase credentials
   - Set up payment gateway keys
   - Configure API endpoints

4. **Build and Run:**
   ```bash
   # Build all containers
   docker-compose build

   # Start all services
   docker-compose up -d

   # View logs
   docker-compose logs -f
   ```

5. **Access Services:**
   - Admin Dashboard: http://localhost:3000
   - Web App: http://localhost:3001
   - Mobile App Metro: http://localhost:8081
   - Restaurant App Metro: http://localhost:8082
   - Rider App Metro: http://localhost:8083

## Development Workflow

1. **Local Development:**
   ```bash
   # Start specific service
   docker-compose up admin

   # Rebuild after changes
   docker-compose up --build admin
   ```

2. **Debugging:**
   - Access container logs: `docker-compose logs [service_name]`
   - Shell access: `docker-compose exec [service_name] sh`
   - Metro logs: `docker-compose logs -f mobile_dev`

3. **Database Management:**
   - MongoDB shell: `docker-compose exec mongodb mongo`
   - Redis CLI: `docker-compose exec redis redis-cli`

## Production Deployment

1. **Build Production Images:**
   ```bash
   docker-compose -f docker-compose.prod.yml build
   ```

2. **Security Considerations:**
   - Use production-grade MongoDB/Redis instances
   - Configure proper network security
   - Use secrets management
   - Enable SSL/TLS
   - Set up monitoring

3. **Scaling:**
   - Use container orchestration (Kubernetes/Swarm)
   - Configure load balancers
   - Set up auto-scaling rules

## Monitoring and Maintenance

1. **Container Health:**
   ```bash
   # Check container status
   docker-compose ps

   # Monitor resource usage
   docker stats
   ```

2. **Backup Strategy:**
   - Regular MongoDB backups
   - Redis persistence
   - Container logs archival

3. **Updates:**
   - Regular security updates
   - Dependency updates
   - Image updates

## Troubleshooting

1. **Common Issues:**
   - Port conflicts
   - Network connectivity
   - Volume permissions
   - Memory/CPU constraints

2. **Debug Commands:**
   ```bash
   # Check container logs
   docker-compose logs [service]

   # Inspect container
   docker inspect [container_id]

   # Network troubleshooting
   docker network inspect [network_name]
   ```

## Security Best Practices

1. **Container Security:**
   - Use official base images
   - Regular security updates
   - Minimal base images
   - No root user execution

2. **Network Security:**
   - Internal network isolation
   - Proper port exposure
   - SSL/TLS configuration
   - API authentication

3. **Data Security:**
   - Encrypted volumes
   - Secure environment variables
   - Regular security audits
   - Access control

## License

This Docker configuration and documentation are covered under the same license as the main project. 


I'll create a DOCKER-PROCESS.md file that explains how to containerize and run the entire food delivery system using Docker. This will include Docker configurations, container relationships, and information flow between services.
I've created a comprehensive DOCKER-PROCESS.md file that details how to containerize and run the entire food delivery system using Docker. The document includes:

1. **Container Architecture** - Visual diagram showing how all services connect
2. **Docker Compose Configuration** - Complete docker-compose.yml for all services
3. **Dockerfile Configurations** - Individual Dockerfiles for each service
4. **Information Flow** - Sequence diagrams for authentication and order processes
5. **Setup Instructions** - Step-by-step guide to get the system running
6. **Development Workflow** - How to develop and debug using Docker
7. **Production Deployment** - Guidelines for production deployment
8. **Monitoring and Maintenance** - How to monitor and maintain the containers
9. **Troubleshooting** - Common issues and how to resolve them
10. **Security Best Practices** - Security guidelines for Docker deployment

Now, to actually implement this Docker environment, we need to create the Dockerfile for each service. Would you like me to:

1. Create the individual Dockerfiles for each service?
2. Create a production-ready docker-compose.prod.yml?
3. Add more detailed environment configuration examples?
4. Add specific monitoring and logging configurations?
5. Create Docker-specific .env.example files for each service?

Let me know what aspect you'd like me to implement next!