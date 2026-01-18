## What is an ingress controller

An ingress controller is usually a load balancer for routing external traffic to your
Kubernetes cluster. It abstracts the complexity of the network traffic to your
Kubernetes cluster and redirect the requests to the proper services. 

It is a bridge between the requests coming to your applications and the specific server to which that request belongs to

## Service: Expose an application running in your cluster behind a single outward facing endpoint, even when the workload is split across multiple backends.

## Ingress: Exposes HTTP and HTTPS routes from outside the cluster to services within the cluster. Traffic routing is controlled by rules defined on the Ingress resource.

## Ingress Controllers: In order for an Ingress to work in your cluster, there must be an ingress controller running. You need to select at least one ingress controller and make sure it is set up in your cluster. 

### kubernetes yaml file for 2 pods and 1 namespace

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

$> kubectl apply -f kay.yaml
# kubectl get pods -n k4y

### Deploy the services

In our case then we will have 2 services, one for each pod, our yaml will look like the one below

kind: Service
apiVersion: v1
metadata:
  name: pod1-service
  namespace: k4y
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: pod1
--
kind: Service
apiVersion: v1
metadata:
  name: pod2-service
  namespace: k4y
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: pod2

### Ingress YAML definition

 The ingress definition will have some key things that is important to
mention:

each path has a match, a type and to which backend service should point to the host is any host string we want to use, as long is being added as entry
in the /etc/hosts file (in my hosts file I have 192.168.1.56 local-dev-env)

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: local-ingress
namespace: k4y
spec:
  ingressClassName: nginx
  rules:
    - host: local-dev-env
      http:
        paths:
          - path: /pod1
            pathType: Prefix
            backend:
              service:
                name:  pod1-service
                port:
                  number: 80
          - path: /pod2
            pathType: Prefix
            backend:
              service:
                name:  pod2-service
                port:
                  number: 80

we need then to apply this manifest file

this will create everything for us, and for verifying that is working we can just
curl
$ curl http://local-dev-env/pod1
{"hello":"world 1"}
$ curl http://local-dev-env/pod2
{"hello":"world 2"}