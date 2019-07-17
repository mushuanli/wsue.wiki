install

```
docker pull neo4j
```

share dirs:
* /conf
* /data
* /import
* /logs
* /metrics
* /plugins
* /ssl

run:
```
docker run -it -d -p 7473:7473 -p 7687:7687 -v /home/neo4j/data:data -v /home/neo4j/logs:/logs --name neo4j neo4j
```

enter cyper shell:(auth info: neo4j/neofj)
```
docker exec -it neo4j bin/cypher-shell
```