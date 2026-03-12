## FalkorDB ##


To deploy:
```
kubectl apply -f falkordb-cluster.yaml

# Watch pods come up (expect 6)
kubectl get pods -n falkordb -w

# Verify cluster formed correctly
kubectl exec -it falkordb-cluster-0-0 -n falkordb -- \
  redis-cli -a <password> cluster info

```


