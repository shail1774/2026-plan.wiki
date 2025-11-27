<img width="1190" height="1684" alt="image" src="https://github.com/user-attachments/assets/d00e8b07-90e8-4bba-b298-5a2ad3bcc256" />


You can use kubectl ingress-nginx to:
● Inspect logs, backends, certs, etc.
● Connect to the Ingress.
● Examine the current configuration.

The three commands that you should try are:

* ● kubectl ingress-nginx lint, which checks the nginx.conf.
* ● kubectl ingress-nginx backend, to inspect the backend (similar to kubectl describe ingress <ingress-name>).
* ● kubectl ingress-nginx logs, to check the logs.

Please notice that you might need to specify the correct namespace for your Ingress
controller with --namespace <name>.