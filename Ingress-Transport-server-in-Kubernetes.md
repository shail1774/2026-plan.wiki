In F5 BIG-IP with Kubernetes (via F5 CIS), a TransportServer is a Custom Resource Definition (CRD) that configures a non-HTTP virtual server on BIG-IP for Layer 4 TCP/UDP traffic termination and load balancing to Kubernetes services.​

### TransportServer Role

The TransportServer CR exposes L4 traffic configuration for a BIG-IP virtual server address, handling protocols like TCP, UDP, or custom services without L7 (HTTP) processing. F5 CIS watches these CRs and programs BIG-IP LTM objects—virtual servers, pools, and pool members—pointing to Kubernetes NodePorts, ClusterIPs, or PodIPs.​

Traffic Flow
BIG-IP Virtual Server: Listens on a VIP (transport server IP/port) provisioned via F5 IPAM/Infoblox.​

Load Balancing: Forwards traffic to k8s service endpoints (e.g., Ingress Controller Service NodePort), which then routes internally to Pods.​

Use Case: Ideal for non-HTTP apps (databases, streaming) or when bypassing Ingress for raw TCP/UDP passthrough in your F5→k8s flow.​

This integrates with your stack: Infoblox→BIG-IP DNS→TransportServer VIP→k8s Ingress/Service→Pod, managed dynamically by CIS.


F5 BIG-IP performs health checks on TransportServer pool members by sending probes from the BIG-IP device to the configured endpoints (Kubernetes NodePorts, ClusterIPs, or Pod IPs) at regular intervals, marking members up/down based on success/failure thresholds to control traffic load balancing.​

Configuration
Health checks are defined in the TransportServer CRD spec under healthMonitors or inherited from the BIG-IP pool configuration created by F5 CIS. Common types include TCP (simple connect to port), HTTP/HTTPS (GET to a path expecting 2xx/3xx), ICMP, or custom UDP.​

Interval: Time between probes (default ~5-10s, configurable).​

Timeout: Max probe duration before failure (e.g., 5s).​

Thresholds: upInterval (consecutive passes to mark healthy, default 1), downInterval (consecutive fails to mark down).​

How Checks Work
BIG-IP initiates probes independently of client traffic (active monitoring).

Success: Pool member added to rotation; failure: Marked down, traffic diverted to healthy members.

CIS dynamically reconciles: Updates pool members from k8s endpoints and applies health monitor to the BIG-IP pool when TransportServer changes.​

In your flow, this ensures only healthy Ingress Controller Services or Pods receive traffic from the TransportServer VIP.​

Example YAML snippet for TransportServer health monitor:

text
spec:
  virtualServer:
    pool: mypool
  healthMonitors:
    - name: tcp
      interval: 5
      timeout: 5
      upInterval: 1
Probes target backend ports; unhealthy members are excluded until recovered.

When a TransportServer pool member is not marked unhealthy despite failures, consider these troubleshooting steps:

Troubleshooting Steps
Verify Health Monitor Configuration: Confirm the TransportServer CRD health monitor settings (interval, timeout, thresholds) align with your desired sensitivity. Too high thresholds or long intervals delay failure detection.​

Check Connectivity & Probe Reachability: Ensure BIG-IP can reach the pool member IP/port from its data plane network. Firewalls, network policies, or routing issues may block health probes even if regular app traffic is fine.​

Validate Probe Type and Target: If using TCP checks, verify the targeted port accepts TCP syn; for HTTP checks, confirm the URI responds with expected status codes (2xx/3xx). Mismatched probe settings cause false positives.​

Examine BIG-IP Logs and Statistics: Review BIG-IP health monitor logs and pool member statistics via the BIG-IP UI or CLI for probe failures, response times, and marking decisions.​

Check CIS Sync Status and Config: The F5 CIS controller must reconcile Kubernetes and BIG-IP state correctly. Look for errors in the CIS logs or Kubernetes events affecting the TransportServer or pool configuration.​

Member Persistence Effects: Session persistence or connection reuse might mask backend failure signals. Temporarily disable persistence to test health monitoring effectiveness.​

Resource Constraints or Failover Delays: Load on BIG-IP or the backend node could delay marking changes. Check resource usage and failover timers.​

Addressing these areas usually resolves failure to mark unhealthy pool members in TransportServer setups with F5 BIG-IP and Kubernetes integration


Monitor TransportServer Status
bash
### # Watch TransportServer status and events
kubectl get transportserver -n <namespace> -w
kubectl describe transportserver <name> -n <namespace>

### # Check status conditions (Ready, VirtualServer status)
kubectl get ts <name> -n <namespace> -o yaml | grep -A10 status:
Check F5 CIS Controller Logs
bash
### # Get CIS pod logs (controller managing TransportServer sync)
kubectl logs -n f5-ingress -l app.kubernetes.io/name=f5-cis -f

### # Specific CIS pod if multiple
kubectl get pods -n f5-ingress -l app.kubernetes.io/name=f5-cis
kubectl logs <cis-pod-name> -n f5-ingress -c f5-cis | grep <transportserver-name>
Verify Pool Members & Endpoints
bash
### # Check associated Service endpoints (pool members)
kubectl get endpoints <service-name> -n <namespace> -o yaml

### # Watch endpoint changes
kubectl get endpoints <service-name> -n <namespace> -w
Events & Troubleshooting
bash
### # All events for TransportServer
kubectl get events -n <namespace> --field-selector involvedObject.kind=TransportServer

### # CIS controller events
kubectl get events -n f5-ingress --field-selector involvedObject.kind=Pod

### # Debug with verbose describe
kubectl describe transportserver <name> -n <namespace> | grep -A20 -B5 "Status\|Events\|Conditions"
Continuous Monitoring Script
bash
### # One-liner to monitor TS + endpoints + CIS logs

watch -n 2 'kubectl get ts,pods,endpoints -n <namespace> && kubectl get ts <name> -n <namespace> -o jsonpath="{.status.conditions[*].type}"'
Replace <namespace>, <name>, <service-name> with your values. CIS logs show reconciliation failures; endpoint changes trigger pool member updates


