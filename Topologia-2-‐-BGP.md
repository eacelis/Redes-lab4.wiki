# BGP
BGP (Border Gateway Protocol) es un protocolo de enrutamiento que se usa para intercambiar rutas entre distintos sistemas autónomos (AS), por ejemplo entre redes de diferentes organizaciones o proveedores de Internet. A diferencia de RIP u OSPF, BGP no elige la ruta solo por distancia, sino también por políticas, como costo, preferencia o acuerdos entre redes. Por eso es el protocolo base que permite que Internet conecte muchas redes distintas entre sí.

## R1
```bash
enable
configure terminal
hostname R1

interface g0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.30.3 255.255.255.0
no shutdown
exit

end
copy running-config startup-config
```

## R2
```bash
enable
configure terminal
hostname R2

interface g0/0
ip address 192.168.30.25 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.40.25 255.255.255.0
no shutdown
exit

interface g0/2
ip address 192.168.60.1 255.255.255.0
no shutdown
exit

end
copy running-config startup-config
```

## R3
```bash
enable
configure terminal
hostname R3

interface g0/0
ip address 192.168.40.3 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.50.1 255.255.255.0
no shutdown
exit

end
copy running-config startup-config
```

## PC0
```bash
IP address: 192.168.10.7
Subnet mask: 255.255.255.0
Default gateway: 192.168.10.1
```

## PC1
```bash
IP address: 192.168.60.7
Subnet mask: 255.255.255.0
Default gateway: 192.168.60.1
```

## PC2
```bash
IP address: 192.168.50.7
Subnet mask: 255.255.255.0
Default gateway: 192.168.50.1
```

## R1 - BGP
```bash
enable
configure terminal
router bgp 100
neighbor 192.168.30.25 remote-as 200
network 192.168.10.0 mask 255.255.255.0
end
copy running-config startup-config
```

## R2 - BGP
```bash
enable
configure terminal
router bgp 200
neighbor 192.168.30.3 remote-as 100
neighbor 192.168.40.3 remote-as 300
network 192.168.60.0 mask 255.255.255.0
end
copy running-config startup-config
```

## R3 - BGP
```bash
enable
configure terminal
router bgp 300
neighbor 192.168.40.25 remote-as 200
network 192.168.50.0 mask 255.255.255.0
end
copy running-config startup-config
```
