# Docker & Kubernetes Rolling Update Exercise

## Overview

This project demonstrates a complete containerization and Kubernetes deployment workflow. It covers building Docker images, publishing them to a container registry, deploying applications to Kubernetes, performing zero-downtime rolling updates, configuring health checks, and rolling back to a previous version when needed.

## Project Objectives

* Containerize a static website using Docker.
* Build and tag multiple image versions.
* Push Docker images to a container registry.
* Deploy the application to Kubernetes with multiple replicas.
* Expose the application using a NodePort Service.
* Configure CPU and memory resource requests and limits.
* Implement readiness and liveness probes.
* Perform a rolling update with no application downtime.
* Roll back to the previous deployment version.

## Project Structure

```text
.
├── Dockerfile
├── index.html
├── deployment.yaml
├── service.yaml
└── README.md
```

## Technologies Used

* Docker
* Docker Hub (or any OCI-compatible container registry)
* Kubernetes
* NGINX
* YAML
* Killercoda (Kubernetes practice environment)

## Building the Docker Image

Build Version 1:

```bash
docker build -t <dockerhub-username>/exercise:1 .
```

Command specification:

* `docker build` builds a Docker image from the current directory.
* `-t <dockerhub-username>/exercise:1` assigns a repository name and tag to the image.
* `.` tells Docker to use the current directory as the build context.

Push the image:

```bash
docker push <dockerhub-username>/exercise:1
```

Command specification:

* `docker push` uploads the tagged image to the container registry.
* The image must be tagged correctly before pushing.

Build Version 2:

```bash
docker build -t <dockerhub-username>/exercise:2 .
```

Command specification:

* This builds a second image version using the same Dockerfile and build context.
* The tag `:2` identifies the updated application version.

Push Version 2:

```bash
docker push <dockerhub-username>/exercise:2
```

Command specification:

* This uploads the second version of the image to the registry.
* Versioned tags make rollback and rollout testing easier.

> Replace `<dockerhub-username>` with your own Docker Hub username.

## Deploying to Kubernetes

Create the Deployment:

```bash
kubectl apply -f deployment.yaml
```

Command specification:

* `kubectl apply` creates or updates Kubernetes resources from a manifest file.
* `-f deployment.yaml` points to the Deployment manifest.
* This command creates the application pods and manages replica scaling.

Create the Service:

```bash
kubectl apply -f service.yaml
```

Command specification:

* `kubectl apply` creates the Service resource from the YAML file.
* The Service exposes the application inside or outside the cluster depending on the type defined in the manifest.

Verify the deployment:

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
```

Command specification:

* `kubectl get deployments` lists all Deployments in the current namespace.
* `kubectl get pods` shows the running pods created by the Deployment.
* `kubectl get svc` displays the Services and their assigned ports or cluster IPs.

## Rolling Update

Update the deployment image:

```bash
kubectl set image deployment/exercise website=<dockerhub-username>/exercise:2
```

Command specification:

* `kubectl set image` updates the container image used by a running workload.
* `deployment/exercise` targets the Deployment named `exercise`.
* `website=<dockerhub-username>/exercise:2` updates the container named `website` to image version `2`.
* This triggers a rolling update without deleting all pods at once.

Monitor the rollout:

```bash
kubectl rollout status deployment/exercise
```

Command specification:

* `kubectl rollout status` watches the progress of the Deployment update.
* It reports whether the rollout is complete, paused, or failing.
* This is useful for confirming zero-downtime updates.

## Rollback

View deployment history:

```bash
kubectl rollout history deployment/exercise
```

Command specification:

* `kubectl rollout history` shows previous revisions of the Deployment.
* It helps identify which version is currently active and which versions are available for rollback.

Roll back to the previous version:

```bash
kubectl rollout undo deployment/exercise
```

Command specification:

* `kubectl rollout undo` reverts the Deployment to the previous revision.
* This is useful when a new version introduces errors or instability.

Verify the rollout:

```bash
kubectl rollout status deployment/exercise
```

Command specification:

* This confirms that the rollback has completed successfully.
* It ensures the Deployment has returned to a healthy state.

## Features Demonstrated

* Docker image creation
* Image versioning
* Container registry integration
* Kubernetes Deployment
* Multiple replicas
* NodePort Service
* Resource requests and limits
* Readiness Probe
* Liveness Probe
* Rolling Updates
* Rollback Strategy

## Learning Outcomes

After completing this project, you will understand how to:

* Build production-ready Docker images.
* Manage image versions effectively.
* Deploy applications on Kubernetes.
* Expose applications using Kubernetes Services.
* Configure health checks for high availability.
* Perform zero-downtime deployments.
* Roll back safely if a deployment fails.

## Prerequisites

* Docker installed
* Kubernetes cluster (or Killercoda)
* kubectl configured
* Docker Hub account

## Notes

This project is intended for educational and hands-on DevOps practice. It demonstrates core concepts used in modern cloud-native application deployments and CI/CD workflows.
