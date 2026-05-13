# Laboratorio 5 — Administración de VLANs

## 2. Direccionamiento de PCs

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

## 3. Configuración de S1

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

## 4. Configuración de S2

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

## 5. Configuración de S3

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

## 6. Configuración de R1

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

> Si el router muestra `fa0/0` en vez de `g0/0`, cambia todas las interfaces `g0/0.X` por `fa0/0.X`.

---

## 7. Comandos de verificación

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

---

## 8. Comandos para capturas y entrega

En cada switch y router:

```cisco
show running-config
```

En switches:

```cisco
show vlan brief
show interfaces trunk
```

En router:

```cisco
show ip interface brief
show ip route
```

En PCs:

```text
arp -a
ping <IP_destino>
```

---

## 9. ACL opcional para la pregunta del laboratorio

Aplicar **solo después** de verificar que toda la conectividad funciona sin ACL.

Objetivo:

- Permitir que VLAN 5 se comunique con VLAN 10.
- Bloquear que VLAN 10 inicie comunicación hacia VLAN 5.
- Permitir que VLAN 10 y VLAN 5 lleguen al gateway de VLAN 1.

Configuración en **R1**:

```cisco
enable
configure terminal

ip access-list extended BLOQUEO_VLAN10_A_VLAN5
permit icmp 192.168.10.0 0.0.0.255 192.168.5.0 0.0.0.255 echo-reply
deny ip 192.168.10.0 0.0.0.255 192.168.5.0 0.0.0.255
permit ip any any
exit

interface g0/0.10
ip access-group BLOQUEO_VLAN10_A_VLAN5 in
exit

end
copy running-config startup-config
```

Verificación de ACL:

```cisco
show access-lists
show running-config
```

Pruebas esperadas:

```text
PC-A -> PC-B: debe funcionar
PC-B -> PC-A: debe fallar
PC-A -> 192.168.1.1: debe funcionar
PC-B -> 192.168.1.1: debe funcionar
```

Para quitar la ACL:

```cisco
enable
configure terminal
interface g0/0.10
no ip access-group BLOQUEO_VLAN10_A_VLAN5 in
exit
no ip access-list extended BLOQUEO_VLAN10_A_VLAN5
end
copy running-config startup-config
```

---

## 10. Comandos útiles si hay errores

Ver interfaces:

```cisco
show ip interface brief
```

Ver VLANs:

```cisco
show vlan brief
```

Ver troncales:

```cisco
show interfaces trunk
```

Ver configuración actual:

```cisco
show running-config
```

Guardar configuración:

```cisco
copy running-config startup-config
```

