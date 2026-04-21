# OSPF
OSPF (Open Shortest Path First) es un protocolo de enrutamiento de **estado de enlace** y de **estándar abierto**. Cada router construye una vista de la topología de red a partir de la información recibida de los demás routers y calcula la mejor ruta usando el algoritmo **SPF de Dijkstra**. Su métrica es el **costo**, que se basa en el **ancho de banda**, por lo que normalmente converge mejor y toma decisiones más precisas que RIP en redes más complejas. 

## R1
```
enable
configure terminal
hostname R1

interface g0/0
ip address 192.168.10.5 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.20.5 255.255.255.0
no shutdown
exit

end
copy running-config startup-config
```

## R2
```
enable
configure terminal
hostname R2

interface g0/0
ip address 192.168.10.6 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

interface loopback 2
ip address 172.16.2.5 255.255.0.0
exit

end
copy running-config startup-config
```

## R3
```
enable
configure terminal
hostname R3

interface g0/0
ip address 192.168.20.6 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.40.1 255.255.255.0
no shutdown
exit

interface loopback 3
ip address 172.17.2.5 255.255.0.0
exit

end
copy running-config startup-config
```

## PC1
```
IP address: 192.168.30.52
Subnet mask: 255.255.255.0
Default gateway: 192.168.30.1
```

## PC2
```
IP address: 192.168.40.52
Subnet mask: 255.255.255.0
Default gateway: 192.168.40.1
```

## R1 - OSPF
```
enable
configure terminal
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
end
copy running-config startup-config
```

## R2 - OSPF
```
enable
configure terminal
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.30.0 0.0.0.255 area 0
network 172.16.0.0 0.0.255.255 area 0
end
copy running-config startup-config
```

## R3 - OSPF
```
enable
configure terminal
router ospf 1
network 192.168.20.0 0.0.0.255 area 0
network 192.168.40.0 0.0.0.255 area 0
network 172.17.0.0 0.0.255.255 area 0
end
copy running-config startup-config
```