https://hub.docker.com/r/progrium/consul/
https://jlordiales.me/2015/02/03/registrator/

```bash
docker run -p 8400:8400 -p 8500:8500 -p 8600:53/udp -h node1 progrium/consul -server -bootstrap -ui-dir /ui
docker run --dns 172.17.42.1 --dns 8.8.8.8 --dns-search service.consul --rm --name ping_test -it busybox
```