# []{#anchor}Kubernetes Nginx Deployment Example

This project demonstrates how to deploy and expose a scalable nginx web
application using Kubernetes Deployments and Services with multiple YAML
files.

## []{#anchor}Project Structure

-   *deployment.yaml* -- Defines the base nginx Deployment configuration
-   *deployment-scale.yaml* -- Defines a scalable nginx Deployment with
    multiple replicas
-   *service.yaml* -- Exposes the nginx app via a Kubernetes Service

## []{#anchor}Setup Instructions

1.  Clone this repository:

1.  Deploy the base nginx Deployment (optional):

    *kubectl apply -f deployment.yaml*

2.  Or deploy the scalable nginx Deployment with multiple replicas:

    *kubectl apply -f deployment-scale.yaml*

3.  Expose the deployment via a Service:

    *kubectl apply -f service.yaml*

4.  Verify resources:

    *kubectl get deployments*

    *kubectl get pods*

    *kubectl get services*

5.  Access the nginx web page:

    -   For local clusters:

        *minikube service nginx-service*

    -   For cloud:

        *kubectl get services*

        Use the external IP shown.

\
\
\
![](Pictures/100002010000055600000300660189946B7B24C4.png){width="6.9252in"
height="3.8929in"}
