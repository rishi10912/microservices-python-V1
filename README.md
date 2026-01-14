# Microservice Architecture and System Design with Python & Kubernetes
---
## Distributed Video-to-MP3 Converter Pipeline

A production-grade, event-driven microservices application that transcodes video files into MP3 format. This project demonstrates a decoupled architecture using Python, Kubernetes, RabbitMQ, and a hybrid database strategy to handle high-volume media processing.

---
## System Architecture
<pre>
┌──────────┐      ┌──────────────┐      ┌──────────────┐
│  Client  │ <──> │ API Gateway  │ <──> │ Auth Service │
└────┬─────┘      └──────┬───────┘      └──────┬───────┘
     │                   │                     │
     │            ┌──────▼──────┐      ┌──────▼──────┐
     │            │   MongoDB   │      │  MySQL DB   │
     │            │  (GridFS)   │      │ (User Data) │
     │            └──────▲──────┘      └─────────────┘
     │                   │
     │            ┌──────▼───────┐
     │            │   RabbitMQ   │
     │            │ (Task Queue) │
     │            └──────┬───────┘
     │                   │
     │            ┌──────▼───────┐      ┌──────────────┐
     └─────────── │  Converter   │ ───> │ Notification │ ───> [Email]
                  │   Service    │      │   Service    │
                  └──────────────┘      └──────────────┘

</pre>
## Tech Stack

Tools
- Python (Flask)
- Kubernetes (Minikube)
- Docker
- RabbitMQ (Message Broker)
- MongoDB (GridFS for binary)
- MySQL (Auth)

---
## Key Features

- Asynchronous Processing: Utilized RabbitMQ to decouple file uploads from heavy transcoding tasks, ensuring the Gateway remains responsive.

- Stateless Authentication: Implemented a dedicated Auth service using JWT to secure the API and manage user sessions across the cluster.

- Scalable Storage: Leveraged MongoDB GridFS to store and stream large media files in chunks, preventing pod memory exhaustion.

- Service Orchestration: Deployed 5+ interconnected services within a Kubernetes cluster, managing service discovery and internal networking.

---
## System Workflow

1. Authentication: User sends credentials to the Gateway, which validates them against the Auth Service (MySQL). A JWT is returned.

2. Upload: User uploads a video. The Gateway stores the binary file in MongoDB GridFS and pushes a message to the video RabbitMQ queue.

3. Transcoding: The Converter Service consumes the message, pulls the video from MongoDB, converts it to MP3, and stores the result back in GridFS.

4. Notification: Once converted, a message is sent to the mp3 queue. The Notification Service consumes this and triggers an email alert to the user.

5. Download: The user uses the unique File ID from their email to request the MP3 through the Gateway.

---

## Future Improvements

### Observability & Monitoring
- Prometheus & Grafana: Integrate Prometheus to collect system metrics (e.g., conversion time, queue depth) and Grafana to visualize cluster health.

### Resilience & Error Handling

- Circuit Breaker Pattern: Implement circuit breakers in the Gateway to prevent cascading failures if the Auth or Converter services experience downtime.

### CI/CD Pipeline
- GitHub Actions: Automate the build and push of Docker images to a registry (like Docker Hub or GCR) upon every commit.

### Scalability & Performance
- Horizontal Pod Autoscaler (HPA): Configure HPA to automatically scale the Converter Service based on CPU/Memory usage or RabbitMQ queue length.

- Redis Caching: Implement a Redis layer to cache JWT validation results and frequently accessed metadata, reducing the load on the MySQL database.

### Enhanced Security

- Rate Limiting: Implement API rate limiting on the Gateway to protect against DoS attacks and resource abuse.