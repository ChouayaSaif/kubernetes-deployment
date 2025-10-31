# Kubernetes Container Management

This project demonstrates the use of **Kubernetes** for container orchestration — from creating Pods to deploying, scaling, and load balancing an application using the **kubectl CLI**.

## Create a Pod with an imperative command

Used an imperative command to create a Pod running the `hello-world` image.

![alt text](image.png)
![alt text](images/image-1.png)

## Create a Pod with imperative object configuration

Created a Pod using an imperative command that references a YAML configuration file.

![alt text](images/image-2.png)

## Create a Pod with a declarative command

Used a declarative approach to apply the desired configuration state defined in hello-world-apply.yaml.

![alt text](images/pod-declarative.png)

listing the pods to ensure 3 replicas exist.

## Load balancing the application

Exposed the Deployment as a Service to distribute traffic evenly across Pods.

![alt text](images/load-balancing-3.png)
![alt text](images/load-balancing-2.png)
![alt text](images/load-balancing-1.png)
