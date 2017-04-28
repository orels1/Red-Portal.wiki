## Launch mongoUI for admin stuff
First label the worker node
```bash
docker node update --label-add red-service=servitor $(docker node ls -q -f name=servitor)
```

Then launch mongo-express on one of them

```bash
docker service create --replicas 1 --network hive-net --name mongo-express --constraint 'node.labels.red-service == servitor' -p 8081:8081 mongo-express
```