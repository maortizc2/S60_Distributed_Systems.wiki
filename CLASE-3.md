# Datos 
- Podemos tener dos vistas al momento de tener un sistema distribuido en múltiples maquinas interconectadas por la red. 
1. **HW ->** la vista de una organización física.
Desde la perspectiva física, el sistema distribuido se desplegará en un
conjunto de máquinas que se interconectan entre si a través de una red
de datos
2. **SW ->** la vista de una organización lógica. 
Desde la perspectiva lógica (tiempo de ejecución) es un conjunto de
procesos que se comunican vía Interprocess Communication (IPCs) (p.ej.,
sockets, RPCs, RMI, HTTP, Mensajería, etc).
3.** !! **-> Desde otro punto de vista se puede ver como un conjunto de
componentes débilmente acoplados los cuales pueden ser desplegados y
escalados de forma independiente.En el corazón de cada servicio, esta la lógica de negocio. El servicio se comunica a través de interfaces muy bien definidas.

---
# ARQUITECTURA
La arquitectura está definida por: 
- Sus componentes reemplazables: organización lógica y física, la interacción y comunicación, la facilidad para el manejo de complejidad y estabilidad.

### Estilos de arquitectura
- Por capas 
- Basada en objetos 
- Basada en eventos 
- Centradas en Datos 
- Publicador/Suscriptor
- PEER to PEER (P2P)

### Bases de datos 
- Bases de datos Distribuidas Homogéneas
- Bases de datos Distribuidas Heterogéneas
- Bases de datos no estructuradas distribuidas
(NoSQL)


