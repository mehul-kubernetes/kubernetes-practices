# Delete Pod
kubectl delete pod nginx-pod

# Delete Pod with custom grace period
kubectl delete pod nginx-pod --grace-period=60

# Forcefully delete Pod
kubectl delete pod nginx-pod --grace-period=0 --force

# Check Pod status
kubectl get pods -w