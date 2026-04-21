# OSPFv3
OSPFv3 (Open Shortest Path First version 3) es un protocolo de enrutamiento de estado de enlace para redes IPv6. A diferencia de los protocolos vector distancia, OSPFv3 construye una vista de la topología de la red y selecciona la mejor ruta usando una métrica llamada costo, asociada al ancho de banda. En IPv6, OSPFv3 se configura creando el proceso con `ipv6 router ospf`, asignando manualmente un `router-id` y habilitando el protocolo por interfaz con `ipv6 ospf 1 area 0`. Para la topología 3 del laboratorio con sección 2 y grupo 5, las direcciones quedan así:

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

## Verificación
```bash
show ipv6 ospf neighbor
show ipv6 protocols
show ipv6 route
```

En `show ipv6 ospf neighbor` los vecinos deben aparecer en estado `FULL` para confirmar que la adyacencia OSPFv3 quedó bien formada.
