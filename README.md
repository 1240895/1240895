```text
diogo> enable
diogo# show running-config

Building configuration...
!
hostname Diogo-Azevedo
!
interface ISEP
 description Eng. Informática, 3.º ano
 no shutdown
!
interface Estagio2027
 description à procura de estágio curricular
 status: up, à espera de ligação
!
router ospf 1
 network redes          area 0
 network back-end       area 1
 network front-end      area 2
!
access-list 100 permit café any
access-list 100 permit projetos any
access-list 100 deny   bugs any      ! nem sempre funciona
!
end

diogo# ping motivação
!!!!!
Success rate is 100 percent (5/5)
```

### Com o que trabalho

**Linguagens:** Java · C · TypeScript · Python  
**Redes:** OSPF · VLANs · ACLs · NAT · DHCP · DNS · Cisco Packet Tracer  
**Web:** Node.js · Express · Angular

### Projetos

- **Rede de um aeroporto:** cablagem, VLANs, OSPF, VoIP e ACLs do Terminal 4, em Cisco Packet Tracer
- **AISafe:** gestão e simulação de tráfego aéreo, em Java e C

### Contacto

1240895@isep.ipp.pt
