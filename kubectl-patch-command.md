kubectl patch command is super handy when you want to update Kubernetes resources without editing the entire YAML file. 
Instead of replacing the whole manifest, you can apply small changes directly.

- Purpose: Modify fields of existing Kubernetes objects (Pods, Deployments, Services, etc.).

kubectl patch <resource-type> <resource-name> -p '<patch-data>'

- Patch Types:
- Strategic Merge Patch (default): Merges changes into the existing spec intelligently.
- JSON Merge Patch: Replaces fields with new values.
- JSON Patch: Applies operations like add, remove, replace.

You can specify patch type with --type:
kubectl patch <resource> <name> --type=<patch-type> -p '<patch-data>'

Examples
1. Add a Label to a Pod
kubectl patch pod basic-pod -p '{"metadata":{"labels":{"env":"dev"}}}'

This adds a label env=dev to the Pod named basic-pod.

2. Update Image of a Deployment
kubectl patch deployment nginx-deployment \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx-container","image":"nginx:1.21"}]}}}}'

Updates the container image from nginx:latest to nginx:1.21.

3. Change Service Type
kubectl patch service my-service -p '{"spec":{"type":"NodePort"}}'

Converts a ClusterIP service into a NodePort service.

4. Using JSON Patch (replace operation)
kubectl patch deployment nginx-deployment \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/replicas","value":5}]'

Changes the replica count to 5 using JSON Patch.

5. Add an Annotation
kubectl patch pod basic-pod -p '{"metadata":{"annotations":{"owner":"shailesh"}}}'

Adds an annotation owner=shailesh to the Pod.

⚡ Tips
- Always quote your patch data ('...') to avoid shell parsing issues.
- Use kubectl get <resource> -o yaml before and after patching to verify changes.
- For complex updates, JSON Patch (--type=json) is often clearer.

# Change replicas to 5
kubectl patch deployment nginx-deployment -p '{"spec":{"replicas":5}}'

# Add a label
kubectl patch pod basic-pod -p '{"metadata":{"labels":{"env":"dev"}}}'


