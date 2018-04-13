```
exploit@luslswh24:~/outils$ ls
jdk-10

docker cp jdk-10/ CONTAINER ID:/

docker exec -it id bash
cd /jdk-10/bin
chmod +x jstatck jmap

./jstack 1 > /threadDump.tdump
./jmap -dump:live,file=/heapDump.hprof 1

docker cp CONTAINER ID:/threadDump.tdump .
docker cp CONTAINER ID:/heapDump.hprof .

docker volume create --driver=vsphere --name=CHATBOT-DEV-DICT@DOC_01_967 -o size=1gb -o attach-as=persistent


Installation de Portainer 

docker service create \
    --name portainer \
    --publish 9000:9000 \
    --constraint 'node.role == manager' \
    --mount type=bind,src=//var/run/docker.sock,dst=/var/run/docker.sock \
    portainer/portainer \
    -H unix:///var/run/docker.sock
```
