In F5 BIG-IP with Kubernetes (via F5 CIS), a TransportServer is a Custom Resource Definition (CRD) that configures a non-HTTP virtual server on BIG-IP for Layer 4 TCP/UDP traffic termination and load balancing to Kubernetes services.​

TransportServer Role
The TransportServer CR exposes L4 traffic configuration for a BIG-IP virtual server address, handling protocols like TCP, UDP, or custom services without L7 (HTTP) processing. F5 CIS watches these CRs and programs BIG-IP LTM objects—virtual servers, pools, and pool members—pointing to Kubernetes NodePorts, ClusterIPs, or PodIPs.​

Traffic Flow
BIG-IP Virtual Server: Listens on a VIP (transport server IP/port) provisioned via F5 IPAM/Infoblox.​

Load Balancing: Forwards traffic to k8s service endpoints (e.g., Ingress Controller Service NodePort), which then routes internally to Pods.​

Use Case: Ideal for non-HTTP apps (databases, streaming) or when bypassing Ingress for raw TCP/UDP passthrough in your F5→k8s flow.​

This integrates with your stack: Infoblox→BIG-IP DNS→TransportServer VIP→k8s Ingress/Service→Pod, managed dynamically by CIS.



