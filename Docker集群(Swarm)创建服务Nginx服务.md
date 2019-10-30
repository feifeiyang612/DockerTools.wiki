删除服务\
`docker service rm nginx`\
创建服务\
`docker service create \`\
`--name nginx \`\
`--publish 8552:8552 \`\
`--replicas=1 \`\
`--constraint 'node.role == manager' \`\
`--mount type=bind,src=/opt/nginx/nginx.conf,dst=/etc/nginx/nginx.conf \`\
`--container-label com.docker.stack.namespace=swarm \`\
`--label com.docker.stack.namespace=swarm \`\
`10.67.117.150:5000/nginx:1.17.3`