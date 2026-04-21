# RIPng
RIPng (Routing Information Protocol Next Generation) es la versión de RIP para IPv6. Es un protocolo de enrutamiento de vector distancia, basado en RIPv2, que mantiene la misma limitación de 15 saltos. A diferencia de RIP para IPv4, en RIPng no se usa el comando `network`; la activación del protocolo se hace directamente sobre cada interfaz con `ipv6 rip <nombre> enable`.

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
