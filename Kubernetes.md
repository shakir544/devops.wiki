### How to debug ? when one of the nodes is down in kubernetes cluster ? 
1. Check the status of nodes in kubernetes cluster. 
```
kubectl get nodes 
```
2. Check if the docker services are running in all the worker nodes. 
```
systemctl status docker 
```
3. Location of the logs in worker nodes 
```
/var/logs/systemlog
```