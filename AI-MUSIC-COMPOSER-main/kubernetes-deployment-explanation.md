Here's a line-by-line explanation of the Kubernetes Deployment and Service configuration:

```markdown
# Kubernetes Deployment Configuration Explanation

This file defines two Kubernetes resources: a Deployment and a Service for the LLM Ops application.

---

## Document Separator
```yaml
---
```
- YAML document separator indicating the start of a new Kubernetes resource
- Separates the Deployment from the Service definition

---

## Deployment Resource

### API Version and Kind
```yaml
apiVersion: apps/v1
kind: Deployment
```
- **apiVersion: apps/v1**: Uses the stable apps API group (Kubernetes 1.9+)
- **kind: Deployment**: Declares this resource as a Deployment, which manages replica sets and rolling updates

### Metadata
```yaml
metadata:
  name: llmops-app
```
- **name**: Unique identifier for this Deployment within the namespace
- Used to reference this resource by other Kubernetes objects

### Deployment Spec
```yaml
spec:
  replicas: 1
```
- **replicas**: Desired number of pod instances to run
- Currently set to 1, meaning only one pod will be maintained

### Selector
```yaml
  selector:
    matchLabels:
      app: llmops-app
```
- **matchLabels**: Defines which pods this Deployment manages
- Ensures the Deployment controls only pods with `app: llmops-app` label
- Critical for scaling and updates

### Pod Template
```yaml
  template:
    metadata:
      labels:
        app: llmops-app
```
- **template**: Blueprint for creating pods
- **labels**: Labels applied to all pods created by this Deployment
- Must match the selector above for proper management

### Pod Specification
```yaml
    spec:
      containers:
```
- **spec.containers**: Defines the containers that will run in each pod

### Container Configuration
```yaml
      - name: llmops-app
        image: us-central1-docker.pkg.dev/gen-lang-client-0729539659/llmops-repo/llmops-app:latest
```
- **name**: Container identifier within the pod
- **image**: Full path to container image in Google Artifact Registry
  - Format: `{registry}/{project}/{repository}/{image}:tag`
  - Uses `latest` tag (not recommended for production)

### Port Configuration
```yaml
        ports:
        - containerPort: 8501
```
- **containerPort**: Port where the application listens inside the container
- 8501 is typically Streamlit's default port

### Environment Variables
```yaml
        env:
        - name: GROQ_API_KEY
          valueFrom:
            secretKeyRef:
              name: llmops-secrets
              key: GROQ_API_KEY
```
- **env**: Environment variables passed to the container
- **GROQ_API_KEY**: API key for Groq AI service
- **secretKeyRef**: References a Kubernetes Secret resource
  - **name**: Secret name (`llmops-secrets`)
  - **key**: Specific key within that secret to extract
- This keeps sensitive credentials out of the configuration

---

## Service Resource

### API Version and Kind
```yaml
apiVersion: v1
kind: Service
```
- **apiVersion: v1**: Uses core API group for Services
- **kind: Service**: Declares this resource as a Service, exposing the application

### Service Metadata
```yaml
metadata:
  name: llmops-service
```
- **name**: Unique identifier for this Service
- Used for DNS resolution within the cluster

### Service Specification
```yaml
spec:
  selector:
    app: llmops-app
```
- **selector**: Routes traffic to pods with label `app: llmops-app`
- Must match the labels in the Deployment's pods

### Port Configuration
```yaml
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8501
```
- **protocol**: TCP protocol for communication
- **port**: External port exposed by the Service (port 80 - standard HTTP)
- **targetPort**: Internal container port to forward traffic to (8501)
- Maps external port 80 to container port 8501

### Service Type
```yaml
  type: LoadBalancer
```
- **type: LoadBalancer**: Creates an external load balancer in GCP
- Assigns an external IP address accessible from the internet
- GCP provisions a network load balancer automatically

---

## Resource Relationships

### How Resources Connect
1. **Deployment** creates/manages Pods with label `app: llmops-app`
2. **Service** uses selector to find these pods
3. **Service** exposes port 80 externally
4. **Service** forwards traffic to container port 8501
5. **Secret** (`llmops-secrets`) provides API key to pods

### Network Flow
```
Internet → LoadBalancer (port 80) → Service → Pod (port 8501) → Container
```

## Security Considerations
- **Secrets**: API key stored separately in Kubernetes Secrets (not shown)
- **Latest Tag**: Using `:latest` tag is risky; consider specific versions for production
- **Replicas**: Single replica provides no high availability; increase for production

## Prerequisites
- Kubernetes cluster with LoadBalancer support (GKE provides this)
- `llmops-secrets` Secret must exist in the same namespace
- Container image must exist in Artifact Registry before deployment
- Proper IAM permissions for service account accessing GKE
```

This configuration sets up a complete deployment with external access for the LLM Ops application using Streamlit on port 8501.