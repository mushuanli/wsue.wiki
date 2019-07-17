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

run(limit listen to ipv4 port):
```
docker run -it --rm -d -p 7473:7473 -p 7687:7687 --env=NEO4J_dbms_connectors_default__listen__address=0.0.0.0 -v /home/neo4j/data:/data -v /home/neo4j/logs:/logs --name neo4j neo4j
```

enter cyper shell:(auth info: neo4j/neofj)
```
docker exec -it neo4j bin/cypher-shell
```

access webconsole(169.254.0.1 is neo4j's host IPv4 address):
```
https://169.254.0.1:7473/browser/
```