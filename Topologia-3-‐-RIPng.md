# RIPng
RIPng (Routing Information Protocol Next Generation) es la versión de RIP diseñada para trabajar con IPv6. Es un protocolo de enrutamiento vector-distancia, así que decide por dónde enviar el tráfico usando principalmente el número de saltos como métrica, y mantiene el mismo límite de 15 saltos que RIP tradicional. Además, se basa en RIPv2, pero en Cisco se diferencia porque no se configura con el comando network, sino que se habilita directamente en cada interfaz con ipv6 rip <nombre> enable. Su función es permitir que los routers compartan rutas IPv6 de forma dinámica para que la red aprenda automáticamente cómo llegar a redes remotas.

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
IPv6 address: 2002:ABCD:1435:C1::52/64
Default gateway: 2002:ABCD:1435:C1::1
```

## PC2
```bash
IPv6 address: 2002:ABCD:1435:D1::52/64
Default gateway: 2002:ABCD:1435:D1::1
```

## R1 - RIPng
```bash
enable
configure terminal
ipv6 router rip infracom

interface g0/0
ipv6 rip infracom enable
exit

interface g0/1
ipv6 rip infracom enable
exit

end
copy running-config startup-config
```

## R2 - RIPng
```bash
enable
configure terminal
ipv6 router rip infracom

interface g0/0
ipv6 rip infracom enable
exit

interface g0/1
ipv6 rip infracom enable
exit

end
copy running-config startup-config
```

## R3 - RIPng
```bash
enable
configure terminal
ipv6 router rip infracom

interface g0/0
ipv6 rip infracom enable
exit

interface g0/1
ipv6 rip infracom enable
exit

end
copy running-config startup-config
```
