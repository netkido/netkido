# Cambios

## 1.0.1

- **Puertos de la LAN:** un puerto quitado de la LAN sale del puente aunque la primera aplicación falle, y no se toca si ya está en otro puente.
- **LAN siempre activa:** la red de la sede se anuncia aunque no haya nada conectado a sus puertos.
- **Hub:** el tráfico entre sedes ya no se pierde en servidores con un `FORWARD` restrictivo en iptables (p. ej. Oracle Cloud).
- **Instalador de sedes:** comprueba antes de inscribirse que el kernel admite WireGuard, VRF, VXLAN y puentes, y lo explica si falta algo.
- **Arranque:** el DHCP de la sede ya no puede bloquear el arranque del agente.
- Agente 2.9.1 y `netkido-hub-apply` 1.5.1.

## 1.0.0

Primera versión de la edición abierta: servidor (`server/install.sh`, comando `netkido`), hub
(`netkido-hub-apply`: WireGuard, FRR con BGP EVPN y aislamiento con nftables) y agente e
instalador de sedes (Debian, Ubuntu, Armbian, Raspberry Pi OS).
