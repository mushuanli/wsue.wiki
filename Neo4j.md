# 安装
这里使用 docker 方式运行：
```
docker pull neo4j
```

docker方式运行时相关目录:
* /conf
* /data
* /import
* /logs
* /metrics
* /plugins
* /ssl

运行，并且允许ipv4 https访问(必须设置NEO4J_dbms_connectors_default__listen__address 要不默认是ipv6):
```
docker run -it --rm -d -p 7473:7473 -p 7687:7687 --env=NEO4J_dbms_connectors_default__listen__address=0.0.0.0 -v /home/neo4j/data:/data -v /home/neo4j/logs:/logs --name neo4j neo4j
```

通过cyper shell执行命令:(auth info: neo4j/neofj)
```
docker exec -it neo4j bin/cypher-shell
```

通过web访问(169.254.0.1 is neo4j's host IPv4 address):
```
https://169.254.0.1:7473/
```
web 是它的控制界面，在web上面可以执行 cyper shell 指令，可以查看 neo4j 状态
最上面是cyper shell 命令行, 中间是数据库状态，下面是一些常用命令链接:
* "Start Learning": neo4j简单介绍
* "Write Code": 几个图数据库例子代码, 双击代码, 会自动复制代码到上面的 cyper shell, 然后点 cyper shell 右边的运行(三角形按钮)，就可以执行
中间就会显示结果
* "Monitor": 系统状态

# 使用
桌面版的 neo4j只支持一个数据库。
如果想清除当前数据库，在 web 左边有 "Clear local data", 或是执行: 
```
MATCH (n) DETACH DELETE n;
```

## CyperSQL语法:

### 清除数据库
```
MATCH (n) DETACH DELETE n;
```

### 查询数据库(RETURN)
```
MATCH (n) RETURN n 
```

### CREATE
create用于创建节点或是联系,创建时指定名字：标签{属性}
标签可以有多个，之间使用：隔开，每个标签也可以也多个属性，都放在{} 内
联系的名字可以省略，联系的两个节点间有方向
```
CREATE (ee:Person { name: "Emil", from: "Sweden", klout: 99 })

CREATE (js:Person { name: "Johan", from: "Sweden", learn: "surfing" }),
(ee)-[:KNOWS {since: 2001}]->(js),(ee)-[:KNOWS {rating: 5}]->(ir),

```

### DELETE
删除节点或联系

删除联系：
```
MATCH (:Person {name: "Emil"})-[r:KNOWS]-(:Person {name: "Johan"}) 
DELETE r
```

删除没有联系的节点：
```
MATCH (n:Person { name: "Emil" } ) delete n
```

删除节点和它所有相关的联系：
```
MATCH (n:Person { name: "Emil" } ) detach delete n
```

### REMOVE
删除节点或联系的属性或标签

### SET
向现有节点或联系添加新属性， 或修改属性值




