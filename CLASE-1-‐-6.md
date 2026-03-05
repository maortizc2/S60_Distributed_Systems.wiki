# 1. Dirección IP

Una dirección **IP** es un identificador de **32 bits** que permite identificar un dispositivo dentro de una red.

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/7bf4a296-9973-4382-9d83-3135f0b367a0" />

Una IP está compuesta por **dos partes**:

| Parte | Función |
|------|------|
| Network | Identifica la red |
| Host | Identifica el dispositivo |

> Ejemplo:
> 192.168.1.25
> 192.168.1 -> red
> 25 -> host



# 2. IP públicas y privadas

## Router

Es el jefe logistico de la casa, es el encargado de repartir los paquetes a la direccion ip que es por el puerto que es.

## NAT(Network Address Translation)

Permite que múltiples dispositivos con IPs privadas salgan a Internet utilizando una única dirección IP pública, traduciendo las peticiones internas hacia el exterior.

> Ejemplo: 
> - Laptop 192.168.0.2
> - Celular 192.168.0.3
> - Tablet 192.168.0.4

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/284fbdbd-b2ec-4eaf-9a48-071e7e24d24d" />

----

### PAT

Esto es un tipo especifico de NAT permite que múltiples dispositivos compartan una misma IP publica usando diferentes puertos.

---
## Proxy

Servidor intermediario que recibe peticiones y las redirige.

| Tipo | Función |
|-----|-----|
| Forward Proxy | Representa al cliente |
| Reverse Proxy | Representa al servidor |

Ejemplo:
Cliente → Proxy → Servidor

---
## Port Forwarding

Mapea puertos externos hacia dispositivos internos.

Ejemplo:

Internet → Puerto 80 → Router → Servidor interno 192.168.0.5

***

## 3. Protocolos de aplicación.

| Protocolo | Uso |
|------|------|
| HTTP | Comunicación web |
| HTTPS | Web segura |
| SMTP | Envío de correos |
| IMAP | Lectura de correos |
| POP3 | Descarga de correos |
| DNS | Traducción nombre → IP y también ayuda a **localizar servicios en Internet**|

> El **DNS** traduce: google.com → 142.250.190.14

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/d5411900-3dd8-466e-87f0-e0a9e078116d" />

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/8e1177ad-01da-40fc-8507-62a3ce6b8233" />

## 4. Modelos de consistencia 

| Modelo | Explicación |
|------|------|
| Strict Consistency | Siempre se ve el valor más reciente |
| Sequential Consistency | Todas las operaciones siguen el mismo orden |
| Eventual Consistency | Los datos eventualmente se sincronizan |

## 5. Conceptos Básicos

| Concepto | Definición |
|------|------|
| Programa | Código compilado |
| Proceso | Programa ejecutándose |
| Mensaje | Comunicación entre procesos |
| Paquete | Fragmento de datos enviado por red |

---

## Que es un sistema distribuido? 
- Un sistema distribuido es un sistema de procesamiento de información que contiene un número de computadores independiente que cooperan entre sí sobre una red de comunicaciones con el fin de alcanzar un objetivo específico.

- Sistema de procesamiento formado por múltiples computadoras independientes que cooperan a través de una red para lograr un objetivo común.

```Proceso A → envía petición → Proceso B```

En un sistema distribuido, si un proceso A
envía una petición a un proceso B y no recibe
respuesta,es imposible saber si:

- B falló
- la red falló
- hay latencia
- el mensaje se perdió

---

## ¿Por qué construir Sistemas Distribuidos?

Permiten:

- aprovechar recursos
- mejorar rendimiento
- mejorar disponibilidad
- escalar sistemas

Hoy casi todas las aplicaciones modernas son **distribuidas**.

Ejemplos:

- Netflix
- Google
- Amazon
- Spotify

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

### Notas
- SPOF: _single point of failure_, es un punto de falla que daña el funcionamiento de todo el sistema en general. 

- repo de la clase: https://github.com/[st0263eafit](https://github.com/st0263eafit)

- **HTTP/2 permite multiplexar múltiples solicitudes en una sola conexión TCP**, mejorando la eficiencia. Las otras opciones son erróneas porque la latencia física depende de la distancia y el ancho de banda depende del medio, no del protocolo.

## Algoritmos de búsqueda de recursos 
- Inundación -> es poco eficiente y muy lento.
- Key-Value -> es determinístico
- Hash -> aleatorio, nace el termino de DHT(tabla hash distribuida), que es un sistema distribuido que permiten pares Clave-Valor de manera eficiente.

## Middleware
- es la comunicación entre objetos/componentes/programas que están distribuidos a través de una red.
- cubre los niveles 5 y 6 del modelo OSI (sesión y presentación) 
- es la carne de la hamburguesa, es lo que va en la mitad y conecta los dos extremos. 
- gestiona todo, la comunicación, la seguridad y el hecho de que uno esté en un sistema operativo diferente a otro.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/48efb33d-76b7-4189-8acb-61f1a00864f4" />

- **Marshalling** (empaqueta) y **Unmarshallin** (desempaquetar) es el proceso de transformar los datos locales a un formato estándar y universal que cualquier maquina pueda entender y nuevamente volverlos a su estado inicial. (adaptadores),

>  Proxie/Stub es un adptador. se encarga de 
> - Marshalling: Convertir los parámetros en un formato estándar.
> - Transporte: Enviar el mensaje a través de la red (usando protocolos como TCP o UDP).
> - Unmarshalling: Recuperar los datos en el extremo remoto para ejecutar la función.

## RPC (remote procedure call)
Es un middleware de invocacion remota, permite que un proceso ejecute un procedimiento, funciono metodo en otro espacio de direccionamiento de manera transparente. Actua como una capa de abstracción sobre la red. 

> La transparencia en RPC significa que el programador invoca funciones sin notar que ocurren en la red, simulando una llamada local. No elimina la latencia de la red, no es una medida de seguridad ni altera el hardware físico.

## Clúster vs Grid computing 
**cluster ->** un grupo de máquinas que actúan como una sola supercomputadora muy eficiente porque están "cerca" y son "iguales". El salón de informática o cualquiera de cómputo de la u. Hace rateras pesadas mas rapido.
Tipos de cluster:
> El clúster de Alto Rendimiento (HPC) está diseñado específicamente para procesar tareas que requieren gran potencia de cálculo de forma coordinada. HAC se enfoca en disponibilidad y HTC en rendimiento a largo plazo.


**Grid computing ->** modelo a gran escala, donde conectas recursos de distintos dueños, en diferentes países y con sistemas variados.Max flexible y masivo.


