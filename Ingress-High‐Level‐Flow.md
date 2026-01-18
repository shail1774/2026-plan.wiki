
### The high-level flow is: user → public DNS and Infoblox → F5 BIG‑IP DNS/GTM → BIG‑IP LTM “transport/virtual server” → k8s Ingress → Service → Pod

### End-to-end flow: Client to Kubernetes Pod via F5 BIG-IP, DNS, and Ingress

## DNS resolution path

The client enters a URL such as app.example.com in the browser.

The client’s resolver queries the public/external DNS hierarchy, which ultimately reaches your Infoblox authoritative DNS for example.com (or for a delegated sub‑zone such as k8s.example.com).​

For app.example.com, Infoblox either:

Directly hosts the record and returns an A/AAAA pointing to BIG‑IP DNS/GTM, or

Delegates the FQDN/zone to BIG‑IP DNS (NS records pointing to BIG‑IP). In this mode, Infoblox sends queries for those names to BIG‑IP DNS/GTM.​

BIG‑IP DNS/GTM and transport/virtual server
BIG‑IP DNS/GTM receives the query and applies GSLB logic (health, topology, site, etc.) to choose the appropriate pool and member, which is typically a BIG‑IP LTM virtual server (your “transport server”).​

BIG‑IP DNS responds with the chosen virtual server IP (VIP) to the client resolver, which caches it and returns it to the client.​

The client now opens TCP/UDP (typically HTTP/HTTPS) to the BIG‑IP LTM VIP (transport server). BIG‑IP LTM performs L4/L7 load balancing to upstream targets based on its virtual server configuration.​

F5 CIS + ExternalDNS + Infoblox

Inside Kubernetes:

F5 CIS watches Kubernetes objects (Ingress, Services, ConfigMaps/CRDs) and programs the BIG‑IP LTM virtual servers and pools that represent your k8s applications.​

F5 CIS can also expose an ExternalDNS-style CRD, where creating an ExternalDNS resource (or annotated Ingress/Service) causes DNS records to be updated on BIG‑IP DNS for the app hostnames.​​

For Infoblox integration, F5 IPAM Controller (FIC) integrates with Infoblox to allocate IP addresses for BIG‑IP LTM VIPs; CIS then uses those IPs for its virtual servers, ensuring IP/DNS consistency across Infoblox and BIG‑IP.​​

Alternatively or additionally, Kubernetes external-dns (the CNCF project) can be configured with the Infoblox provider to dynamically create/update app.example.com records directly in Infoblox from Ingress/Service resources.​

BIG‑IP → k8s Ingress → Service → Pod

Once traffic hits BIG‑IP LTM (transport server):

BIG‑IP LTM VIP is configured (by CIS) with a pool of upstream endpoints:

Either directly to Pod IPs via an overlay (e.g., VXLAN, cluster IP mode), or

More commonly in your design, to the Kubernetes Ingress Controller’s Service (e.g., NGINX Ingress Service with type LoadBalancer/NodePort/ClusterIP exposed via BIG‑IP).​​

When using an Ingress controller:

BIG‑IP LTM forwards HTTP(S) traffic to the Ingress Controller Service (for example, nginx-ingress-controller), typically via a nodePort or clusterIP reached through a specific tunnel/route.​​

The Ingress controller receives the request, matches the Host header and path to an Ingress rule, and selects the appropriate backend Service (k8s app service).​

The Kubernetes Service (ClusterIP or headless) load balances across the selected app Pods using kube-proxy or ipvs/ebpf depending on cluster configuration.​​

The Pod receives the request and sends responses back along the reverse path: Pod → Service → Ingress controller → BIG‑IP LTM → client.​

Putting it together with your components
End‑to‑end for “F5 BIG‑IP + F5 CIS + Transport server + k8s ingress controller + External DNS + Infoblox DNS + k8s app service + k8s app pod”:

DNS and IP lifecycle

Infoblox manages authoritative zones and IPAM; F5 IPAM Controller requests VIPs from Infoblox for BIG‑IP LTM virtual servers.​​

CIS configures BIG‑IP virtual servers (transport servers) using those VIPs and links them to Kubernetes apps or Ingress.​

CIS/ExternalDNS and/or external-dns with Infoblox provider publish or update DNS records (A/AAAA/CNAME) in BIG‑IP DNS or Infoblox pointing app hostnames to:

BIG‑IP DNS, which returns a BIG‑IP LTM VIP (GTM case), or

Directly to the BIG‑IP LTM VIP (no GTM) if simpler.​

Data‑plane flow

Client → external DNS recursion → Infoblox → BIG‑IP DNS/GTM (optional) → BIG‑IP LTM VIP (transport server).​

BIG‑IP LTM VIP → k8s Ingress Controller Service (e.g., NGINX) → k8s app Service (ClusterIP) → k8s app Pod.​​

Diagram description
Conceptual left‑to‑right diagram (as created):

Client/User
→ External DNS (public resolver)
→ Infoblox Authoritative DNS
→ F5 BIG‑IP DNS/GTM
→ F5 BIG‑IP LTM (Virtual/Transport Server)
→ Kubernetes Ingress Controller (e.g., NGINX)
→ Kubernetes Service (ClusterIP)
→ Kubernetes App Pod.​

