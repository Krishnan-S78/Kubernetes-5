Kubernetes Nginx Deployment Example

This project demonstrates how to deploy and expose a scalable nginx web
application using Kubernetes Deployments and Services with multiple YAML
files.

deployment-scale.yaml       ----> yaml file for kuberetes server

apiVersion: apps/v1
kind: Deployment
metadata: 
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 4
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16.1
        ports:
        - containerPort: 80


service.yaml                 ---->  SERVICE.yaml file for exposing port 
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort




Project Structure

-   *deployment.yaml* -- Defines the base nginx Deployment configuration
-   *deployment-scale.yaml* -- Defines a scalable nginx Deployment with
    multiple replicas
-   *service.yaml* -- Exposes the nginx app via a Kubernetes Service


Setup Instructions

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
