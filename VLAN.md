# Administración de VLANs

## Configuración de PC

### PC-A

```text
IP Address: 192.168.5.52
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.5.1
```

### PC-B

```text
IP Address: 192.168.10.52
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.10.1
```

### PC-C

```text
IP Address: 192.168.15.52
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.15.1
```

---

## Configuración de S1

```cisco
enable
configure terminal
hostname S1

line console 0
logging synchronous
exit

interface vlan 1
ip address 192.168.1.5 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1

vlan 5
name Estudiantes52
vlan 10
name Docentes52
vlan 15
name Administrativos52
exit

interface fa0/1
switchport mode trunk
exit

interface fa0/2
switchport mode trunk
exit

interface fa0/5
switchport mode access
switchport access vlan 5
exit

end
copy running-config startup-config
```

---

## Configuración de S2

```cisco
enable
configure terminal
hostname S2

line console 0
logging synchronous
exit

interface vlan 1
ip address 192.168.1.10 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1

vlan 5
name Estudiantes52
vlan 10
name Docentes52
vlan 15
name Administrativos52
exit

interface fa0/1
switchport mode trunk
exit

interface fa0/2
switchport mode trunk
exit

interface fa0/10
switchport mode access
switchport access vlan 10
exit

end
copy running-config startup-config
```

---

## Configuración de S3

```cisco
enable
configure terminal
hostname S3

line console 0
logging synchronous
exit

interface vlan 1
ip address 192.168.1.15 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1

vlan 5
name Estudiantes52
vlan 10
name Docentes52
vlan 15
name Administrativos52
exit

interface fa0/1
switchport mode trunk
exit

interface fa0/15
switchport mode access
switchport access vlan 15
exit

end
copy running-config startup-config
```

---

## Configuración de R1

```cisco
enable
configure terminal
hostname R1

line console 0
logging synchronous
exit

interface g0/0.1
encapsulation dot1Q 1
ip address 192.168.1.1 255.255.255.0
exit

interface g0/0.5
encapsulation dot1Q 5
ip address 192.168.5.1 255.255.255.0
exit

interface g0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface g0/0.15
encapsulation dot1Q 15
ip address 192.168.15.1 255.255.255.0
exit

interface g0/0
no shutdown
exit

end
copy running-config startup-config
```

---

## Comandos de verificación

### En switches

```cisco
show vlan brief
show interfaces trunk
show running-config
```

### En router

```cisco
show ip interface brief
show ip route
show running-config
```

### Pings recomendados

Desde **PC-A**:

```text
ping 192.168.10.52
ping 192.168.15.52
ping 192.168.1.1
```

Desde **PC-B**:

```text
ping 192.168.5.52
ping 192.168.15.52
ping 192.168.1.1
```

Desde **PC-C**:

```text
ping 192.168.5.52
ping 192.168.10.52
ping 192.168.1.1
```
