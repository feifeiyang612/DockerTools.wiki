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
## 推送镜像到私服步骤：

* a、拉取镜像，后跟镜像仓库名称，如果要指定某个版本，可以带上tag。

   `docker pull <repo>[:tag]`

* b、列出所有镜像，能得到镜像的相关基本信息。

    ` docker images`

* c、删除镜像。可以根据镜像ID，或者镜像仓库名称进行删除。

   `docker rmi <IMAGE ID>/<repo>`

* d、镜像打标。可以将此操作与Git打标进行类比，相当于是release一个可用的镜像版本。

   `docker tag <repo> 172.21.32.102:5000/<repo>[:tag]`

* e、镜像推送。同样是可以借鉴Git领域的push操作，将打包好的镜像推送给远程仓库（即为Docker Registry）。

   `docker push 172.21.32.102:5000/<repo>[:tag]`