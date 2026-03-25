🔹 1. Create a Namespace
kubectl create namespace my-namespace

✅ Other useful namespace commands4
List all namespaces:
kubectl get namespaces

Describe a namespace:
kubectl describe namespace my-namespace 

Delete a namespace:
kubectl delete namespace my-namespace

🔹 2. Create a Deployment
kubectl create deployment my-app --image=nginx --replicas=2 -n my-namespace

Check deployment:
kubectl get deployment -n my-namespace

Describe deployment:
kubectl describe deployment my-app -n my-namespace

Delete deployment:
kubectl delete deployment my-app -n my-namespace

🔹 3. Create a Service
kubectl expose deployment my-app --type=ClusterIP --port=80 --target-port=80 -n my-namespace

Check services:
kubectl get svc -n my-namespace

Delete service:
kubectl delete svc my-app -n my-namespace

🔹 4. Create a Pod directly
kubectl run my-pod --image=nginx -n my-namespace

Get pods:
kubectl get pods -n my-namespace

Describe pod:
kubectl describe pod my-pod -n my-namespace

Delete pod:
kubectl delete pod my-pod -n my-namespace

🔹 5. Create a ConfigMap
kubectl create configmap my-config --from-literal=key1=value1 -n my-namespace

Get ConfigMaps:
kubectl get configmap -n my-namespace

Delete ConfigMap:
kubectl delete configmap my-config -n my-namespace

🔹 6. Create a Secret
kubectl create secret generic my-secret --from-literal=password=myPass123 -n my-namespace

Get secrets:
kubectl get secret -n my-namespace

Delete secret:
kubectl delete secret my-secret -n my-namespace

🔹 7. Create a PersistentVolumeClaim (PVC)
kubectl create pvc my-pvc --storage=1Gi --access-mode=ReadWriteOnce -n my-namespace

Get PVCs:
kubectl get pvc -n my-namespace

Delete PVC:
kubectl delete pvc my-pvc -n my-namespace

🔹 8. Create a Horizontal Pod Autoscaler (HPA)
kubectl autoscale deployment my-app --cpu-percent=50 --min=2 --max=5 -n my-namespace

Get HPA:
kubectl get hpa -n my-namespace

Delete HPA:
kubectl delete hpa my-app -n my-namespace

🔹 9. Check All Resources in Namespace
kubectl get all -n my-namespace

