# Docker networking 

If we execute the command ```docker network ls``` we will get the default networks of docker (if we have not created any before). These are the bridge, the host and the none networks. Btw, DRIVER = network type.

In Docker there are 7 types of networks: the 3 default networks above, the user defined bridge, the MACVLAN, the IPVLAN (L2 and L3) and the overlay network.

## The default bridge network
It's the default network in Docker. When you create a container without specifying a network, it will use the default bridge.
To be more specific, when you create a new container wothput specifying the network, Docker automatically creates a virtual ethernet interface and links it to the Docker zero bridge.
We can inspect the bridge by executing ```docker inspect bridge``` to see the network's configuration.

If for example we build a container with a nginx image:
```docker run -itd --rm --name aragorn nginx```

And we inspect the bridge again, we will se that the container we just created is attached to it.
If we take a look to the IP Address, we can see that each container has its own inside the same docker network. That means that they can comunicate with each other, basically because Docker acts like a switch. Let's test it!

First of all, create another container:
```docker run -itd --rm --name legolas busybox```

Now, let's connect to the firstone we created:
```docker exec -it aragorn sh```

```
apt update
apt install iputils-ping -y
```
Inside that container, ping the IP Address of the second one. It connects!
Also, try to ping the internet. It also connects to the internet!

```
apt install iproute2 -y
```
If inside the container we execute the command ```ip route``` we can see the enrouting table of my container, that means we can check where does it sends the packages depending on the destination IP.

```default via 172.17.0.1 dev eth0``` means:
* “Para cualquier destino que no esté en mi red local, envía los paquetes a 172.17.0.1 usando la interfaz eth0.”
* 127.17.0.1 is the docker0 bridge IP in the Docker host.
* This means you can access the internet or external networks.
* 
```172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.2``` means:
* “Estoy conectado a la red 172.17.0.0/16 a través de eth0, y mi IP dentro de esa red es 172.17.0.2.”
* defines the local network of the container (172.17.0.0).
* The /16 means that all the IPs from 172.17.0.0 to 172.17.255.255 are int he same local network and can communicate without passing thougth the gateway.
* dev eth0 means that it's connected to the interface eth0.
* src 172.17.0.2 means that that's the IP the container will use as an origin to send packages inside this network.


📌 In summary:

    172.17.0.0/16 → red local de contenedores en el bridge por defecto. Container's local network in the bridge by default. 

    172.17.0.1 → gateway (host Docker).

    172.17.0.2 → IP of the container in that network.


                Internet
                   ▲
                   │
          (NAT in the docker host)
                   │
      ┌────────────┴─────────────┐
      │        docker0           │   (virtual bridge in the linux host of Docker Desktop)
      │   IP: 172.17.0.1/16      │
      └────────────┬─────────────┘
                   │
         vethXXXX (host) ←→ eth0@ifXX (container)
                   │
         ┌───────────────────────────┐
         │        Container          │
         │ IP: 172.17.0.2/16          │
         │ Gateway: 172.17.0.1        │
         └───────────────────────────┘


However, my nginx server is not accessible from the internet. If you type the ip from your browser, you won't be able to access, unless you open the port.

If we delete the container and re-create it using:
```
docker run -itd --rm -p 80:80 --name aragorn nginx
```
Here we are telling Docker to expose the port 80 of this container to the port of of my computer.
Now we can access the container from our computer (use the IP in the ports section when executing ```docker ps -a```).

## The user defined bridge network (create your own network please and thank you)

It is a good practice to create your own bridge network instead of using the default one. It's extremelly easy:
```docker network create ring``` to create your own bridge network.
```docker network ls``` to check if it was created.

Now to create a container and attach it to your bridge network:
```docker run -itd --rm --network ring --name gimli alpine```

Connect to the container using ```docker exec -it gimli sh``` and execute:
```
apk update
apk add iproute2 iputils
```
Now we can execute ```bridge link``` to check the connections (in this case it is empty). TODO: check if I can add an example.

As you may already be thinking, yes, the containers deployed in your bridge network are isolated from the rest of the bridge networks, including the default.

Something awesome of using a user defined bridge is that containers have DNS, meaning we can connect one container with another one using their names. For example, let's create another container in this network:
```docker run -itd --rm --network ring --name gandalf alpine```
Connect to it:
```docker exec -it gimli sh```
And inside execute ```ping gandalf```. Cool, ah?

## The host network

When you deploy a container using the default host network, it doesn't have its own network, it shares it with the host. Let's test it:
First, inspect the host network: ```docker inspect host```
Now create a nginx container using the host network:
```docker run -itd --network host --name frodo nginx```

Notice a detail: in mac I have to execute it without the rm flag, because when I use the host network, the host is not my mac, it's the Linux VM where docker is running.
That's why if I inspect the host again I don't see anything related to the container. If i want to check it you have to do something like this:
```docker inspect frodo | grep -A 50 NetworkSettings```
There you can see that the network the container is using is the host.

It may sound obvious, but something interesting about this container is that it's accessible from your computer without oppening any ports. However, I cannot show this in my mac, but if you do these steps in a Linux machine, you would be able to check it.

Why would you use the host as the network? For some particular cases it can be interesting, for example, when you don't want to isolate a container from your host, for example if you are working in a VPN (tbh honest this doesn't bother us as data engineers)

## The None network

When you deploy a container using the none network, it disconnects completly the container from any network. The container doesn't have a network interface apart from 'lo' (loopback). Basically it's like if the container was isolated from the host network and any bridge network.

If we create a container using the none network:
```docker run -it --network none --name orc busybox sh```
Now execute:
```ip address```
We can see that we only see the intern loopback interface, the rest are virtual interfaces or tunnels existing in the kernel but not active.

If for example we connect to gimli: ```docker exec -it gimli sh```
And execute ```ìp address```, we see the eth0 connection.

This can be useful for containers that don't have to be connected no any network for security reasons for example.

## The MACVLAN (not available in mac)

The macvlan directly connects docker containers to the physical host. Basically, it acts like a virtual machine.
To create one:
```
docker network create -d macvlan --subnet [ ] --gateway [ ] \
-o parent=[ ] axe
```

-d stands for the driver, --subnet is my local netowrk subnet, --gateway is the gateway in my network and --parent is the macvlan link to the physical host (our host network interface).

To get all this in a mac we need to execute:
```ipconfig getifaddr en0``` to get the IP
```ipconfig getoption en0 subnet_mask``` to get the subnet mask
```ipconfig getoption en0 router``` to get the gateway.
We can also get the subnet, which would be: 192.168.1.0 (if my ip was 192.168.1.11, which is not lol)
```networksetup -listallhardwareports``` to get the parent (en0)

To create a container in this network:
```
docker run -itd --rm --network axe --ip [ ] --name sauron
```

If I connect using ```docker exec -it sauron sh``` and I execute ```ip address show``` I can see that it's connected but if I ping the host ip, I don't get an answer, because all the macvlan go to the same port.

To solve this, we have to execute ```ip link set [parent] promisc on```

If you deploy a server in this network, you can access it in your computer as it's in your host.

## The MACVLAN 802.1q

## The IPVLAN (L2 and L3)

The IPVLAN L2 also connects to the host like the macvlan but they allow the host to share its mac addresses with the container

The IPVLAN L3 does not connect to the host like if it was a switch, but like if it was a router.

# Clean docker

So far we have done a lot of stuff on docker, and we have deleted images, containers, volumes and networks. But we can check if there's anything else taking space:
```
docker system df
```
In my case: 
```
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          0         0         526.1MB   526.1MB (100%)
Containers      0         0         0B        0B
Local Volumes   0         0         0B        0B
Build Cache     20        0         688.4MB   688.4MB
```
To clean up images:
```
docker image prune -a
```
To clean up compilation cache:
```
docker builder prune --all
```
If you want all at the same time:
```
docker system prune -a --volumes
```






















