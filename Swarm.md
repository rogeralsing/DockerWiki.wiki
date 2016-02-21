# Create a Swarm Cluster

## Create the Discovery Token
`sid=$(docker run swarm create)`

## Create the Master
`docker-machine create -d virtualbox --swarm --swarm-master --swarm-discovery token://$sid swarm-master`

## Create a Worker
`docker-machine create -d virtualbox --swarm --swarm-discovery token://$sid swarm-node-01`

Or

`docker-machine create -d virtualbox --engine-label itype=frontend --swarm --swarm-discovery token://$sid swarm-node-01`

## Activating the master node

`eval "$(docker-machine env --swarm swarm-master)"`


## Resources

https://docker.wistia.com/medias/fp7kyhmvei

https://docker.wistia.com/medias/fp7kyhmvei