# MTM-IPv6-Config-Basic
MTM IPv6 Labs es una colección de laboratorios prácticos diseñados para el aprendizaje, experimentación y validación de tecnologías IPv6 modernas utilizando Docker, Containerlab y software de código abierto.
# Lab 01 - IPv6 Básico con Containerlab

## Objetivos

* Comprender las direcciones IPv6 Global Unicast.
* Comprender las direcciones Link-Local.
* Configurar IPv6 manualmente.
* Verificar conectividad extremo a extremo.
* Analizar Neighbor Discovery (ND).
* Comprender ICMPv6.
* Introducir conceptos básicos de enrutamiento IPv6.

---

# Topología

```text
      PC1                    R1                     PC2
2001:db8:1::10      2001:db8:1::1         2001:db8:2::20
                           |
                    2001:db8:2::1

      eth1 -------- eth1  R1  eth2 -------- eth1
```

## Redes

| Segmento | Prefijo         |
| -------- | --------------- |
| LAN-A    | 2001:db8:1::/64 |
| LAN-B    | 2001:db8:2::/64 |

---

# Despliegue

## Archivo lab01.clab.yml

```yaml
name: lab01

topology:
  nodes:
    r1:
      kind: linux
      image: frrouting/frr:latest

    pc1:
      kind: linux
      image: alpine:latest

    pc2:
      kind: linux
      image: alpine:latest

  links:
    - endpoints:
        - pc1:eth1
        - r1:eth1

    - endpoints:
        - r1:eth2
        - pc2:eth1
```

## Iniciar laboratorio

```bash
sudo containerlab deploy -t lab01.clab.yml
```

## Verificar despliegue

```bash
sudo containerlab inspect -t lab01.clab.yml
```

---

# Configuración del Router

Ingresar al router:

```bash
docker exec -it clab-lab01-r1 bash
```

Habilitar forwarding IPv6:

```bash
sysctl -w net.ipv6.conf.all.forwarding=1
```

Configurar interfaces:

```bash
ip -6 addr add 2001:db8:1::1/64 dev eth1
ip -6 addr add 2001:db8:2::1/64 dev eth2

ip link set eth1 up
ip link set eth2 up
```

Verificar:

```bash
ip -6 addr
```

---

# Configuración de PC1

Ingresar:

```bash
docker exec -it clab-lab01-pc1 sh
```

Instalar herramientas:

```bash
apk add iproute2 iputils
```

Configurar IPv6:

```bash
ip -6 addr add 2001:db8:1::10/64 dev eth1
```

Eliminar gateway de administración de Containerlab:

```bash
ip -6 route del default via 3fff:172:20:20::1 dev eth0
```

Agregar gateway correcto:

```bash
ip -6 route add default via 2001:db8:1::1 dev eth1
```

---

# Configuración de PC2

Ingresar:

```bash
docker exec -it clab-lab01-pc2 sh
```

Instalar herramientas:

```bash
apk add iproute2 iputils
```

Configurar IPv6:

```bash
ip -6 addr add 2001:db8:2::20/64 dev eth1
```

Eliminar gateway de administración:

```bash
ip -6 route del default via 3fff:172:20:20::1 dev eth0
```

Agregar gateway correcto:

```bash
ip -6 route add default via 2001:db8:2::1 dev eth1
```

---

# Validación

## Verificar direcciones

```bash
ip -6 addr
```

Debe aparecer:

* Dirección Global Unicast (2001:db8::/64)
* Dirección Link-Local (fe80::/64)

---

## Conectividad PC1 -> Router

```bash
ping -6 2001:db8:1::1
```

---

## Conectividad PC2 -> Router

```bash
ping -6 2001:db8:2::1
```

---

## Conectividad extremo a extremo

Desde PC1:

```bash
ping -6 2001:db8:2::20
```

Resultado esperado:

```text
0% packet loss
```

---

# Neighbor Discovery

Limpiar caché:

```bash
ip -6 neigh flush dev eth1
```

Generar tráfico:

```bash
ping -6 -c 1 2001:db8:1::1
```

Ver tabla:

```bash
ip -6 neigh
```

Estados esperados:

* REACHABLE
* STALE
* DELAY

---

# Captura de ICMPv6

En R1:

```bash
tcpdump -i eth1 -n icmp6
```

Desde PC1:

```bash
ping -6 2001:db8:1::1
```

Mensajes observables:

* Neighbor Solicitation (NS)
* Neighbor Advertisement (NA)
* Echo Request
* Echo Reply

---

# Limpieza

Eliminar laboratorio:

```bash
sudo containerlab destroy -t lab01.clab.yml
```

---

# Resultados Esperados

Al finalizar este laboratorio el estudiante comprenderá:

* Direccionamiento IPv6.
* Neighbor Discovery.
* ICMPv6.
* Forwarding IPv6.
* Routing IPv6 básico.
* Operación de redes IPv6 en Containerlab.

```
```
