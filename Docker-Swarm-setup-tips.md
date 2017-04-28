## Launch mongoUI for admin stuff
```bash
docker service create --replicas 1 --network hive-net --name mongo-express --constraint 'node.labels.red-service == servitor' -p 8081:8081 mongo-express
```