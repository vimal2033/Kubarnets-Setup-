# Kubernetes Nginx Deployment Example

This project demonstrates a basic Kubernetes setup for deploying an Nginx application using Pods, Deployments, Services, and Ingress resources. It is designed to showcase DevOps skills in container orchestration, service exposure, and ingress management.

## Project Structure

- [`deployment-pod.yaml`](f:/Kubarnets-Setup/deployment-pod.yaml): Defines a Deployment for running multiple replicas of an Nginx container.
- [`pod.yaml`](f:/Kubarnets-Setup/pod.yaml): Defines a standalone Pod running an Nginx container.
- [`service-pod.yaml`](f:/Kubarnets-Setup/service-pod.yaml): Exposes the Nginx application via a Kubernetes Service of type LoadBalancer.
- [`ingress-pod.yaml`](f:/Kubarnets-Setup/ingress-pod.yaml): Configures Ingress to route external HTTP traffic to the Nginx Service.

## Features

- **Deployment**: Scalable Nginx deployment with 3 replicas.
- **Service**: LoadBalancer service for external access.
- **Ingress**: HTTP routing for domain-based access.
- **Namespace Isolation**: All resources are deployed in the `next-name` namespace.

## Usage

1. **Create Namespace** (if not already created):
    ```sh
    kubectl create namespace next-name
    ```

2. **Deploy Resources**:
    ```sh
    kubectl apply -f deployment-pod.yaml
    kubectl apply -f service-pod.yaml
    kubectl apply -f ingress-pod.yaml
    ```

3. **(Optional) Deploy Standalone Pod**:
    ```sh
    kubectl apply -f pod.yaml
    ```

4. **Verify Deployments**:
    ```sh
    kubectl get all -n next-name
    ```

5. **Access Application**:
    - Use the external IP from the Service or configure DNS for the Ingress host (`nextapp-example.com`).

## Skills Demonstrated

- Kubernetes resource management (Pods, Deployments, Services, Ingress)
- YAML configuration
- Namespace usage
- Service exposure and HTTP routing

---

> **Note:** Update the Ingress and Service resource names as needed to match your DNS