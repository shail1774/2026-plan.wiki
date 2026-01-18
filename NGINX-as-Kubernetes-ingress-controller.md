What is an ingress controller

An ingress controller is usually a load balancer for routing external traffic to your
Kubernetes cluster. It abstracts the complexity of the network traffic to your
Kubernetes cluster and redirect the requests to the proper services. 

It is a bridge between the requests coming to your applications and the specific server to which that request belongs to

Service: Expose an application running in your cluster behind a single outward facing endpoint, even when the workload is split across multiple backends.

Ingress: Exposes HTTP and HTTPS routes from outside the cluster to services within the cluster. Traffic routing is controlled by rules defined on the Ingress resource.

Ingress Controllers: In order for an Ingress to work in your cluster, there must be an ingress controller running. You need to select at least one ingress controller and make sure it is set up in your cluster. 

kubernetes yaml file for 2 pods and 1 namespace

kind: Namespace
apiVersion: v1
metadata:
name: k4y
labels:
name: k4y--
apiVersion: v1
kind: Pod
metadata:
name: pod1
namespace: k4y
labels:
app: pod1
spec:
containers:- name: pod1
image: local-fastapi-example-pod-1
imagePullPolicy: Never
restartPolicy: Never

--
apiVersion: v1
kind: Pod
metadata:
name: pod2
namespace: k4y
labels:
app: pod2
spec:
containers:- name: pod2
image: local-fastapi-example-pod-2
imagePullPolicy: Never
restartPolicy: Never

Give it an apply by running the apply command
kubectl apply
$> kubectl apply -f kay.yaml