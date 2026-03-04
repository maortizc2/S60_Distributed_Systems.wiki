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

3. **!!**-> Desde otro punto de vista se puede ver como un conjunto de
componentes débilmente acoplados los cuales pueden ser desplegados y
escalados de forma independiente.En el corazón de cada servicio, esta la lógica de negocio. El servicio se comunica a través de interfaces muy bien definidas.

---
# ARQUITECTURA
La arquitectura está definida por: 
- Sus componentes reemplazables: organización lógica y física, la interacción y comunicación, la facilidad para el manejo de complejidad y estabilidad.

### Estilos de arquitectura
# ARQUITECTURA
La arquitectura está definida por: 
- Sus componentes reemplazables: organización lógica y física, la interacción y comunicación, la facilidad para el manejo de complejidad y estabilidad.

### Estilos de arquitectura
- Por capas 

Es ordenado y seguro, cada capa solo habla con la de abajo, lo que protege los datos y facilita el mantenimiento, puede llegar a ser mas lento ya que el dato debe atravesar todas las capas para llegar el final a esto se le llama efecto túnel.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/a9ef7c62-6365-4c99-8a30-f8f7eb25d478" />

- Basada en objetos

Es buena encapsulando, los detalles funcionan como si algo estuviera oculto tras una interfaz, lo que hace que sea muy modular. Las llamadas a objetos remotos pueden ser muy demoradas y el acoplamiento entre quien llama y quien responde suele ser aún más costoso en tiempo.

<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/a2d1bcad-ca01-4d9b-9d45-14e435338d53" />

- Basada en recursos

Es estandar y simple, cualquier dispositivo que entienda HTTP puede usarla, complica procesos que requieren muchos pasos seguidos

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/e88b967e-17c6-4aec-9fb6-1118b2941f13" />

- Basada en eventos 

- Centradas en Datos 

- Publicador/Suscriptor

Es super desacoplado lo que permite que sea escalable, como es tan libre no siempre se puede saber si la operación se hizo totalmente bien.

<img width="802" height="283" alt="image" src="https://github.com/user-attachments/assets/cb318836-4d9a-406c-850b-9d4e5986bc4b" />


- PEER to PEER (P2P)

resiliencia extrema, si un nodo cae el sistema sigue vivo, cada computadora actua como cliente y servidor al tiempo, es muy dificil de adminitsrar y la seguridad es un reto, ay que no hay un recepcionista. 

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/33c9b491-d46b-49d7-8447-af56845de136" />

### Bases de datos 
- Bases de datos Distribuidas Homogéneas
- Bases de datos Distribuidas Heterogéneas
- Bases de datos no estructuradas distribuidas
(NoSQL)


