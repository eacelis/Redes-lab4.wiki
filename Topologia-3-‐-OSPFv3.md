# OSPFv3
OSPFv3 (Open Shortest Path First version 3) es un protocolo de enrutamiento de estado de enlace para redes IPv6. Permite que los routers intercambien información de la red y calculen automáticamente la mejor ruta hacia cada destino usando una métrica de costo basada en el ancho de banda.

## R1
```bash
enable
configure terminal
hostname R1
ipv6 unicast-routing

interface g0/0
ipv6 address 2001:ABCD:1435:A1::5/64
no shutdown
exit

interface g0/1
ipv6 address 2002:ABCD:1435:B1::5/64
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
ipv6 unicast-routing

interface g0/0
ipv6 address 2001:ABCD:1435:A1::6/64
no shutdown
exit

interface g0/1
ipv6 address 2002:ABCD:1435:C1::1/64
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
ipv6 unicast-routing

interface g0/0
ipv6 address 2002:ABCD:1435:B1::6/64
no shutdown
exit

interface g0/1
ipv6 address 2002:ABCD:1435:D1::1/64
no shutdown
exit

end
copy running-config startup-config
```

## PC1
```bash
IP address: 2002:ABCD:1435:C1::52
Prefix length: 64
Default gateway: 2002:ABCD:1435:C1::1
```

## PC2
```bash
IP address: 2002:ABCD:1435:D1::52
Prefix length: 64
Default gateway: 2002:ABCD:1435:D1::1
```

## R1 - OSPFv3
```bash
enable
configure terminal
ipv6 router ospf 1
router-id 1.1.1.1
exit

interface g0/0
ipv6 ospf 1 area 0
exit

interface g0/1
ipv6 ospf 1 area 0
exit

end
copy running-config startup-config
```

## R2 - OSPFv3
```bash
enable
configure terminal
ipv6 router ospf 1
router-id 2.2.2.2
exit

interface g0/0
ipv6 ospf 1 area 0
exit

interface g0/1
ipv6 ospf 1 area 0
exit

end
copy running-config startup-config
```

## R3 - OSPFv3
```bash
enable
configure terminal
ipv6 router ospf 1
router-id 3.3.3.3
exit

interface g0/0
ipv6 ospf 1 area 0
exit

interface g0/1
ipv6 ospf 1 area 0
exit

end
copy running-config startup-config
```
