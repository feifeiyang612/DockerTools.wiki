````
rm -rf /opt/registry/docker
mkdir -p /opt/registry
docker service rm registry
docker service create \
--name registry \
--publish 5000:5000 \
--replicas=1 \
--env REGISTRY_STORAGE_DELETE_ENABLED=true \
--constraint 'node.role == manager' \
--mount type=bind,src=/opt/registry,dst=/var/lib/registry \
--mount type=bind,src=/opt/registry/config.yml,dst=/etc/docker/registry/config.yml \
--container-label com.docker.stack.namespace=swarm \
--label com.docker.stack.namespace=swarm \
registry:2.7.1

docker service rm registry-ui
docker service create \
--name registry-ui \
--publish 15000:80 \
--replicas=1 \
--constraint 'node.role == manager' \
--env REGISTRY_URL=http://172.21.32.102:5000 \   //私服地址及端口 
--env DELETE_IMAGES=true \
--env REGISTRY_TITLE="Docker Registry" \
--container-label com.docker.stack.namespace=swarm \
--label com.docker.stack.namespace=swarm \
joxit/docker-registry-ui:static
````
##### 其中，config.yml配置文件如下：

````
version: 0.1
log:
  fields:
    service: registry
storage:
  cache:
    blobdescriptor: inmemory
  filesystem:
    rootdirectory: /var/lib/registry
http:
  addr: :5000
  headers:
    Access-Control-Allow-Origin: ['*']
    X-Content-Type-Options: [nosniff]
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
````
