# OSPFv3
OSPFv3 (Open Shortest Path First version 3) es un protocolo de enrutamiento de estado de enlace diseñado para redes IPv6. Su función es permitir que los routers compartan información sobre las redes que conocen y, con eso, calcular automáticamente la mejor ruta hacia cada destino. A diferencia de protocolos más simples como RIP, OSPFv3 construye una visión más completa de la topología de la red, por lo que suele ofrecer una convergencia más rápida y un enrutamiento más eficiente. Además, selecciona rutas usando una métrica de costo, normalmente asociada al ancho de banda del enlace.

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
