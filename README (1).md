<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy a RAG API to Kubernetes

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-devops-kubernetes)

**Author:** Vince Gayatgay  
**Email:** vincegayatgay132@gmail.com

---

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_y7z8a9b0)

---

## Introducing Today's Project!

In this project, I will deploy a Retrieval-Augmented Generation (RAG) API to a Kubernetes cluster, ensuring it runs reliably and can scale automatically.
I'm doing this project to learn how to manage, orchestrate, and deploy containerized AI applications in a cloud-native environment using Kubernetes.
Kubernetes will help me by providing automated deployment, scaling, and management of the API containers, making the application more robust, portable, and easier to maintain across different environments.

### Key services and concepts

Key concepts I learnt include how Kubernetes provides a platform to deploy, scale, and manage containerized applications reliably. Deployments manage Pods by ensuring the desired number of replicas are running and automatically replacing any that fail. 

Services route traffic to the correct Pods, providing a stable network endpoint even when Pods are recreated. NodePort allows access to Services from outside the cluster, and Pods act as the smallest deployable units that run the actual containers. Together, these components enable scalable, resilient, and accessible applications.

### Challenges and wins

This project took me approximately 1hr and 15 mins to complete. The most challenging part was understanding how Kubernetes manages Pods and Services, and correctly configuring NodePort to access my API from outside the cluster. It was most rewarding to see the RAG API running successfully in Kubernetes, accessible from my laptop, and working reliably even when Pods were restarted or scaled.

### Why I did this project

I did this project because I wanted to learn how to deploy and manage AI applications in a scalable, cloud-native environment using Kubernetes. One thing I’ll apply from this is the practice of containerizing applications and using Kubernetes Deployments and Services to ensure they run reliably and are easily accessible, which will be useful for future AI or web projects.

---

## Setting Up My Docker Image

In this step, I’m setting up the environment and preparing the RAG API for deployment. I need a Docker image because Kubernetes runs applications as containers, and having the API packaged in a Docker image ensures it can be deployed, managed, and scaled consistently across the cluster.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_i9j0k1l2)

### What the Docker image contains

I ran docker images and saw the list of available images, including the RAG API image I built. Which reflects the application code, dependencies, and runtime environment packaged together for deployment.

### Docker image vs container

---

## Installing Kubernetes Tools

In this step, I’m installing Kubernetes and the necessary tools such as kubectl and a local cluster environment like Minikube or kind. I need these tools because they allow me to create, manage, and interact with the Kubernetes cluster, which is required to deploy and orchestrate my containerized RAG API.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_u1v2w3x4)

### Verifying the tools are installed

I installed Minikube using the official installation instructions for my operating system. I installed kubectl by following the official setup guide and configuring it to communicate with the cluster. I could tell both installations were successful by running minikube status and kubectl version, which showed that the cluster and CLI were correctly installed and ready to use.

### Minikube vs kubectl

---

## Starting My Kubernetes Cluster

In this step, I’m starting my Kubernetes cluster using Minikube. Minikube will create a local single-node cluster that simulates a full Kubernetes environment. I also need to load my Docker image into the cluster so that the RAG API can be deployed and run within Kubernetes.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_g3h4i5j6)

### Loading the Docker image into Minikube

I started the Kubernetes cluster by running minikube start, which initialized a local single-node cluster simulating a full Kubernetes environment. After the cluster was running, I loaded my Docker image into the cluster using minikube image load <your-image-name> so that the RAG API would be available for deployment. To verify that everything was set up correctly, I ran kubectl get nodes and saw the node status as Ready, confirming that the cluster was active and ready to run my containerized application.

### Why load image into Minikube

I needed to load my Docker image into Minikube because Minikube runs its own isolated Docker environment, separate from the host machine. The eval $(minikube docker-env) command configures the shell to use Minikube’s Docker daemon, allowing me to build or load images directly into the cluster. Without loading the image into Minikube, Kubernetes would not be able to access the container, and the API could not be deployed. 

This is different from regular Docker because, in a standard Docker setup, images are stored in the host machine’s Docker environment and are immediately accessible, whereas Minikube requires the image to be explicitly available within its own environment.

---

## Deploying to Kubernetes

In this step, I’m deploying the Kubernetes cluster. I need a Deployment because it manages the desired state of my application, ensuring that the specified number of replicas of the API are running, and automatically handles updates, scaling, and restarts in case of failures. Using a Deployment makes the API more reliable and easier to maintain in a production-like environment.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_s5t6u7v8)

### How the Deployment keeps my app running

The deployment.yaml file tells Kubernetes how to deploy and manage the RAG API application. The key parts are the spec section, which defines the desired state, and the template, which specifies the pod configuration. The image field specifies the Docker image (rag-app) that Kubernetes should use for the container. 

The replicas field means that Kubernetes should maintain one instance of the API running at all times. Other important parts include the container port (8000) and environment variables, which configure the application inside the container.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_a3b4c5d6)

### What did you observe when checking your pods?

I ran kubectl get pods and saw a Pod created by my Deployment. The Pod had the name rag-app-deployment-<replicaset-id>-<unique-id> and status Running, which means the container is successfully running and ready to serve requests. The READY column showed 1/1, which indicates that one container in the Pod is ready out of one total container. 

This command lists all Pods in the cluster, showing their current status, how many containers are ready, and how many times they have restarted. It helps me verify that my Deployment is correctly managing the Pods and that the RAG API container is active and running as expected.

---

## Creating a Service

In this step, I’m creating a Kubernetes Service for my RAG API. I need a Service because, while my Deployment is running the API in a Pod, Pods are ephemeral and their IP addresses can change whenever they are restarted or recreated. A Service provides a stable network endpoint that allows me to consistently access the RAG API, even if the underlying Pod changes. To make the API accessible from my laptop outside the cluster, I’m using a NodePort, which opens a port on the node and routes traffic to the Service, ensuring that I can reach my API reliably from outside the Kubernetes environment.

### What does the service.yaml file do?

The service.yaml file tells Kubernetes how to provide a stable network endpoint for my RAG API. The selector finds Pods by matching the label app=rag-api, ensuring that traffic is routed only to the correct Pods created by my Deployment. The port configuration allows the Service to listen on port 8000 internally and route incoming requests to the same port on the Pods, where the RAG API is running. NodePort enables access from outside the cluster by opening a port on the node, forwarding traffic to the Service, which then sends it to the appropriate Pod. This setup ensures that, even if Pods are recreated with new IP addresses, I can consistently access the API from my laptop.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_m5n6o7p8)

### What kubectl commands did you run to create the service?

I applied my Service file by running kubectl apply -f service.yaml and then verified that the Service was created by running kubectl get services. Each column provides important information: NAME shows the Service name, TYPE indicates NodePort, meaning it is accessible from outside the cluster, CLUSTER-IP is the internal IP for Pods to communicate with the Service, EXTERNAL-IP shows <none> for NodePort services in Minikube, PORT(S) shows the mapping 8000:3xxxx/TCP (where 8000 is the Service port and 3xxxx is the NodePort), and AGE shows how long the Service has been running. This confirms that traffic from my laptop can reach the NodePort on the node, which the Service forwards to port 8000 on the Pod running the RAG API, ensuring consistent access even if Pods are recreated.

---

## Accessing My API Through Kubernetes

In this step, I’m testing the RAG API to ensure it is accessible through Kubernetes. This involves sending requests to the NodePort on the Minikube node and verifying that the Service correctly routes the traffic to the Pod running the API. The goal is to confirm that the API works as expected when deployed in the cluster and can be reached reliably from outside the Kubernetes environment.

![Image](http://learn.nextwork.org/curious_teal_bold_lulo/uploads/ai-devops-kubernetes_y7z8a9b0)

### How I accessed my API

I tested my API by running a curl command to send a question to the RAG API endpoint in Kubernetes. The response showed a correct, context-aware answer generated by the API, which confirms that the Service, Pod, and container are all working together properly. The main difference between Docker and Kubernetes deployment is that Docker runs containers locally in isolation, whereas Kubernetes manages containers at scale, providing features like automated restarts, load balancing, and consistent networking, ensuring the API remains accessible and reliable even if Pods fail or are recreated.

### Request flow through Kubernetes

The request flow went from my computer to the Minikube node at the NodePort, then to the Kubernetes Service (rag-app-service), and finally to the Pod running my RAG API. The Service routed traffic by using its selector (app=rag-api) to find the correct Pod and forward the request to port 8000, where the API container is listening. NodePort enabled access by opening a port on the node that allows my computer to reach the Service from outside the cluster. 

Once the request reaches the container, the RAG API processes it, retrieves context from Chroma, sends it to Ollama, generates a response, and the response travels back through the same path to my computer. This flow demonstrates how NodePort, Service, and Pod work together to make the API accessible, reliable, and scalable in Kubernetes.

---

## Testing Self-Healing

### What did you observe when you deleted the pod?

### How the Service routed traffic to the new pod

---

---
