## DevOps CI/CD Project

### Tools Used
- GitHub
- Jenkins
- Docker
- Kubernetes
- Node.js

### Flow
1. Code pushed to GitHub
2. Jenkins builds Docker image
3. Image pushed to DockerHub
4. Kubernetes deploys application
5. App accessible via NodePort

### Output
http://<node-ip>:30007
