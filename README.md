# Simple Frontend-Backend Application with Kubernetes

A full-stack web application demonstrating a Node.js/Express frontend communicating with a Flask backend, deployed on Kubernetes.

## 📋 Overview

This project is a simple user information form application that showcases:
- **Frontend**: Node.js/Express web server serving an interactive form
- **Backend**: Flask REST API for processing form submissions
- **Deployment**: Kubernetes manifests for production-ready deployment
- **Containerization**: Docker images for both services

## 🏗️ Architecture

```
User Browser
    ↓
[Frontend Node.js Service] ← Port 3000
    ↓
[Backend Flask Service] ← Port 5000
```

### Components

| Service | Technology | Port | Purpose |
|---------|-----------|------|---------|
| Frontend | Node.js/Express | 3000 | User interface - form submission |
| Backend | Flask (Python) | 5000 | API endpoint - processes form data |

## 📁 Project Structure

```
.
├── docker-compose.yml              # Local development with Docker
├── frontend/                        # Node.js/Express frontend
│   ├── app.js                      # Express server
│   ├── index.html                  # User form
│   ├── package.json                # Dependencies
│   └── Dockerfile                  # Frontend container image
├── backend/                         # Flask backend API
│   ├── app.py                      # Flask server
│   ├── requirements.txt            # Python dependencies
│   └── Dockerfile                  # Backend container image
└── k8s/                            # Kubernetes deployment manifests
    ├── frontend-node-deployment.yaml
    └── backend-flask-deployment.yaml
```

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose (for local development)
- Kubernetes cluster (Minikube, EKS, GKE, etc.)
- kubectl configured to access your cluster

### Option 1: Local Development with Docker Compose

```bash
# Start both services
docker-compose up -d

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
```

### Option 2: Kubernetes Deployment

#### 1. Build and Push Docker Images

```bash
# Build frontend image
docker build -t your-registry/frontend-app:latest ./frontend

# Build backend image
docker build -t your-registry/backend-app:latest ./backend

# Push to registry
docker push your-registry/frontend-app:latest
docker push your-registry/backend-app:latest
```

#### 2. Deploy to Kubernetes

```bash
# Apply all manifests
kubectl apply -f k8s/

# Verify deployment
kubectl get deployments
kubectl get services
kubectl get pods
```

#### 3. Access the Application

For Minikube:
```bash
minikube service frontend-node-service
```

For cloud clusters:
```bash
# Get the external IP
kubectl get svc frontend-node-service

# Access via: http://<EXTERNAL-IP>:3000
```

## 🔌 API Endpoints

### Frontend
- **GET** `/` - Serves the user form

### Backend
- **POST** `/process` - Accepts JSON data and returns processed response
  ```json
  Request: { "name": "John Doe", "email": "john@example.com", "age": 25 }
  Response: { "message": "Flask received: John Doe" }
  ```

## 🔧 Configuration

### Environment Variables

The frontend service reads the backend URL from environment variables:
- `BACKEND_URL` - URL to Flask API (default: `http://localhost:5000`)

In Kubernetes, this is set in the deployment manifest:
```yaml
env:
- name: BACKEND_URL
  value: "http://backend-flask-service:5000"
```

## 📊 Kubernetes Resources

### Resource Requirements
Both services include resource requests and limits:
- **Frontend**: 100m CPU / 128Mi memory requested, 500m CPU / 256Mi memory limit
- **Backend**: Configure as needed for Flask workload

### Services
- **frontend-node-service**: ClusterIP service exposing port 3000
- **backend-flask-service**: ClusterIP service exposing port 5000

## 🐛 Troubleshooting

### Frontend cannot reach backend
- Verify backend service is running: `kubectl get svc backend-flask-service`
- Check service DNS: `kubectl exec -it <frontend-pod> -- nslookup backend-flask-service`
- Review environment variables: `kubectl exec -it <frontend-pod> -- env | grep BACKEND`

### Pods not starting
- Check resource availability: `kubectl describe node`
- Review pod events: `kubectl describe pod <pod-name>`
- View logs: `kubectl logs <pod-name>`

### Images not found
- Verify images are in registry: `docker images`
- Check image references in deployment manifests

## 📝 Development

### Building Locally

Frontend:
```bash
cd frontend
npm install
node app.js
```

Backend:
```bash
cd backend
pip install -r requirements.txt
python app.py
```

### Docker Build

```bash
# Frontend
docker build -t frontend-app:dev ./frontend
docker run -p 3000:3000 -e BACKEND_URL=http://localhost:5000 frontend-app:dev

# Backend
docker build -t backend-app:dev ./backend
docker run -p 5000:5000 backend-app:dev
```

## 📦 Dependencies

### Frontend
- express
- axios
- path

### Backend
- Flask

See `frontend/package.json` and `backend/requirements.txt` for complete lists.

## 🔄 Service Communication

In Kubernetes, services communicate using internal DNS:
- **Frontend → Backend**: `http://backend-flask-service:5000`

The backend service name is automatically resolvable within the cluster.

## 📜 License

This project is provided as-is for learning and development purposes.
