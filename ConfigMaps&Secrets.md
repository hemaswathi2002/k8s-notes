1. What are ConfigMaps and Secrets?

Both allow us to separate configuration from application code and Pod specifications.
ConfigMap	Secret
Stores non-sensitive configuration	Stores sensitive information
Example: app name, environment, database host	Example: passwords, API keys, tokens
Data is stored as plain text in the Kubernetes object	Data is Base64-encoded by default, not encrypted by default

Why do we need them?

Without a ConfigMap, configuration might be hardcoded in the Pod manifest:

env:
  - name: APP
    value: frontend


If configuration changes across development, testing, and production, we need a manageable way to provide different values.

With a ConfigMap:

envFrom:
  - configMapRef:
      name: frontend-config


Now the configuration is stored separately from the Pod specification.

Benefits:
- Reuse configuration across workloads.
- Keep application images independent of environment-specific settings.
- Simplify configuration management.
- Avoid hardcoding sensitive values in application manifests.
Note: Updating a ConfigMap does not automatically restart Pods or update environment variables already set in running containers.

2. Creating a ConfigMap
Method 1: From literal values
kubectl create configmap frontend-config \
  --from-literal=APP=frontend \
  --from-literal=ENVIRONMENT=production


Method 2: From a file
kubectl create configmap frontend-config \
  --from-file=app.properties


The file's contents are stored under its filename as a key.
Method 3: From a YAML manifest
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
data:
  APP: frontend
  ENVIRONMENT: production


Apply it:
kubectl apply -f frontend-config.yaml


Useful commands
kubectl get configmaps
kubectl describe configmap frontend-config
kubectl get configmap frontend-config -o yaml



3. Creating a Secret
Method 1: From literal values
kubectl create secret generic frontend-secret \
  --from-literal=username=appuser \
  --from-literal=password='example-password'


Use example credentials only for practice.
Method 2: From files
kubectl create secret generic app-secret \
  --from-file=credentials.txt


Method 3: From a YAML manifest
apiVersion: v1
kind: Secret
metadata:
  name: frontend-secret
type: Opaque
stringData:
  username: appuser
  password: example-password


stringData accepts plain strings; Kubernetes converts them into Secret data when storing the object.

Important: Base64 encoding is not encryption. Avoid committing real credentials to Git. Production environments should use encryption at rest, restrictive RBAC, and preferably an appropriate external secret-management solution.
Useful commands
kubectl get secrets
kubectl describe secret frontend-secret
kubectl get secret frontend-secret -o yaml


Avoid displaying actual Secret values in shared terminals or logs.

4. Four common Secret types
Secret type	Purpose
Opaque	General-purpose key-value data; default type
kubernetes.io/tls	TLS certificate and private key
kubernetes.io/dockerconfigjson	Credentials for private container registries
kubernetes.io/service-account-token	Service account authentication token

Modern Kubernetes typically uses short-lived, projected service account tokens rather than manually creating long-lived service account token Secrets.

5. Three ways to inject configuration into a Pod

1. Environment variables

Use env to inject individual keys or envFrom to inject all keys.
envFrom:
  - configMapRef:
      name: frontend-config
  - secretRef:
      name: frontend-secret


Best for applications that read configuration from environment variables.




2. Volume mounts

Mount ConfigMap or Secret keys as files inside the container.
volumes:
  - name: config-volume
    configMap:
      name: frontend-config


Best for applications that read configuration files.




3. Command-line arguments

Pass configuration to the container's process using command and args.
args:
  - "--environment=production"


Best when the application supports command-line flags. Avoid putting secrets in arguments because they may be exposed through process information or logs.



env vs envFrom
env — inject a specific key:
env:
  - name: APP
    valueFrom:
      configMapKeyRef:
        name: frontend-config
        key: APP


envFrom — inject all keys:
envFrom:
  - configMapRef:
      name: frontend-config


Use secretKeyRef when injecting one key from a Secret. Use secretRef inside envFrom to inject all keys.

6. Mounting ConfigMaps as files
Mount all keys as files
volumes:
  - name: html-volume
    configMap:
      name: frontend-config

containers:
  - name: frontend
    image: nginx
    volumeMounts:
      - name: html-volume
        mountPath: /usr/share/nginx/html


Each ConfigMap key becomes a file in the mounted directory.

For example, a key named index.html becomes a file named index.html.
Mount only selected keys using items
volumes:
  - name: html-volume
    configMap:
      name: frontend-config
      items:
        - key: index.html
          path: index.html


- With items, only listed keys are projected.
- Without items, all keys are projected as files.
- The path specifies the filename relative to the mount directory.
Directory vs file mounts
Configuration	Result
mountPath: /usr/share/nginx/html	Mounts the volume at a directory
mountPath: /usr/share/nginx/html/index.html without subPath	Mounts the volume over that path; generally not suitable for mounting one file
mountPath: /usr/share/nginx/html/index.html with subPath: index.html	Mounts one file at the specified file path

Example of mounting one file:
volumeMounts:
  - name: html-volume
    mountPath: /usr/share/nginx/html/index.html
    subPath: index.html


Remember: Mounting a volume over a directory can hide existing image files in that directory. Use subPath when you want to mount a single file without replacing the whole directory.

7. What happens when configuration changes?
Method	What happens after the ConfigMap changes?
Environment variable	Existing container environment remains unchanged
Volume mount without subPath	Projected files update eventually
Volume mount with subPath	Mounted file does not receive automatic updates
Immutable ConfigMap or Secret	Data cannot be modified

For a volume-mounted file, updates are not necessarily instantaneous. The application may also need to reload or re-read the file to use the new value.

To restart a Deployment after changing configuration:
kubectl rollout restart deployment/frontend-deploy


Check the rollout:
kubectl rollout status deployment/frontend-deploy



8. Immutable ConfigMaps and Secrets
An immutable object prevents its data from being updated after creation.
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
immutable: true
data:
  APP: frontend
  ENVIRONMENT: production


Advantages:
- Prevents accidental data changes.
- Reduces unnecessary updates and processing by the API server.
- Makes configuration changes more controlled.
Limitation: You cannot change its data in place. Typically, create a replacement object and update the workload to reference it. If deleting and recreating an object, consider dependencies and downtime.

9. RBAC: Who can read Secrets?
RBAC stands for Role-Based Access Control. It determines which identities can perform which actions on Kubernetes resources.

ServiceAccount (app-sa)

The identity used by an application running in Kubernetes.



Role (secret-reader)

Defines permissions, such as get or list Secrets, within one namespace.



RoleBinding

Connects a Role or ClusterRole to a user, group, or ServiceAccount in a namespace.



Role vs ClusterRole and their bindings
Permission setup	Scope
Role + RoleBinding	Resources within the RoleBinding's namespace
ClusterRole + RoleBinding	ClusterRole permissions applied within the RoleBinding's namespace
ClusterRole + ClusterRoleBinding	Cluster-scoped permissions, potentially across all namespaces

A ClusterRoleBinding does not automatically grant access to every resource in every namespace; the actual scope depends on the rules in the ClusterRole.
Check whether an identity can read Secrets
kubectl auth can-i get secrets \
  --as=system:serviceaccount:production:app-sa \
  -n production


Expected output:
yes


or
no


This checks authorization for that identity, assuming you have permission to perform the impersonation check.
Inspect RBAC bindings
kubectl get rolebindings -A
kubectl get clusterrolebindings


To inspect a particular Role:
kubectl describe role secret-reader -n production