
# Redes/ repaso
 ## Dirección IP  
- Es un identificador de 32 bits.
<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/7bf4a296-9973-4382-9d83-3135f0b367a0" />

- Este compuesto por 2 partes, la primera parte se utiliza para identificar la red , la segunda parte se utiliza para el host.

<img width="200" height="100" alt="image" src="https://github.com/user-attachments/assets/73c80ac9-8f84-4b21-83a0-1804a7a21584" />

***

### IP públicas y privadas
- Router: es el jefe logistico de la casa, es el encargado de repartir los paquetes a la direccion ip que es por el puerto que es

- NAT(Network Address Translation): permite que múltiples dispositivos con IPs privadas salgan a Internet utilizando una única dirección IP pública, traduciendo las peticiones internas hacia el exterior.

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/284fbdbd-b2ec-4eaf-9a48-071e7e24d24d" />

 > PAT: esto es un tipo especifico de NAT permite que múltiples dispositivos en red privada compartan una única dirección IP publica

- Proxy: tiene la función de recibir diferentes peticiones y redirigir hacia el servidor que procesara la petición. Dos tipos básicos: **forwarding proxy** y **reverse proxy**.

- Port forwarding: reglas del mapeo de puesto hacia direcciones INTERNAS PRIVADAS al mismo puerto o a otro, se configura en el acces router.

***

## Protocolos de aplicacion.
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/d5411900-3dd8-466e-87f0-e0a9e078116d" />

- HTTP: web (protocolo de comunicacion)
- HTTPS: web seguro 
- SMTP/ IMAP/ POP3: mail
- DNS: servicio que perimite la traduccion de Nombres a IP y de IP a nombres (ejemplo de un nombre: hotsname.domain), ademas los DNS ayudan a localizar recursos.

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/8e1177ad-01da-40fc-8507-62a3ce6b8233" />

## Modelos de consistencia 
1. Strict Consistency (Consistencia Estricta)
2. Sequential Consistency (Consistencia Secuencial)
3. Eventual Consistency (Consistencia Eventual)

# Introducción - conceptos básicos 
- programa: código que se compila.
- proceso: código que se ejecuta 
- mensaje: se utiliza para comunicar el proceso 
- paquete: porcion del mesaje que se envia por la red 

## Que es un sistema distribuido? 
" Un sistema distribuido es un sistema de procesamiento de información que contiene un número de computadores independiente que cooperan entre sí sobre una red de comunicaciones con el fin de alcanzar un objetivo específico".

En un sistema distribuido, si un proceso A
envía una petición a un proceso B y no recibe
respuesta, es IMPOSIBLE saber el porque.

## ¿Por qué construir Sistemas Distribuidos?
Necesidad de aprovechar eficientemente los recursos, mejorar la
**disponibilidad** y **rendimiento**, y enfrentar las dinámicas
cambiantes y desafíos actuales de las organizaciones y la
informática a** escala**.
Ya todas las apps hoy en día son distribuidas, muy pocas son
centralizadas o standalone.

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

