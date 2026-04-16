**RIPv1:** protocolo de enrutamiento dinámico de vector distancia. Decide la mejor ruta usando el número de saltos y es una versión con clase, por lo que no incluye la máscara de subred en sus actualizaciones.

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

## R1 - RIPv1
```
enable
configure terminal
router rip
version 1
network 192.168.10.0
network 192.168.20.0
end
copy running-config startup-config
```

## R2 - RIPv1
```
enable
configure terminal
router rip
version 1
network 192.168.10.0
network 192.168.30.0
network 172.16.0.0
end
copy running-config startup-config
```

## R3 - RIPv1
```
enable
configure terminal
router rip
version 1
network 192.168.20.0
network 192.168.40.0
network 172.17.0.0
end
copy running-config startup-config
```
